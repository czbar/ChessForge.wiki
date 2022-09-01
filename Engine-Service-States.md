# Engine Service States

The Engine Service will be in one of the following states:
* NOT_READY
* IDLE
* CALCULATING
* STOPPING

## NOT_READY
The engine is not accepting any commands. Either the service is not running, or the `readyok` message has not been received yet.

## IDLE
The engine is ready. There is no evaluation currently being performed and we do not expect any messages from the engine.
The service will accept any command except `stop`. If the first command received is `go`, it will check if there is a queued `position `command and send it first.

## CALCULATING
The engine is currently evaluating. The service will accept a `stop` command and `position` or `go `commands. Those latter two will result in sending the `stop `command to the engine and, once back in the IDLE mode, running the new requested evaluation.   

## STOPPING
The service has sent the `stop `command to the engine and is awaiting the `bestmove `message. Once received, the service will enter the IDLE mode. It will also enter the IDLE mode if the wait for `bestmove `times out. 

# Notes

Terminology: 
* **Commands** are sent from the application to the engine.
* **Messages** are sent by the engine to the application.

When sending a `position `command the service will first send a `setoption name mpv value` command where the `value `is set by the application based on its configuration (default is 5).  