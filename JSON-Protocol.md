## POST /1/execute

Schedules a execution task, returns immediately, does not wait for completion. The result must be polled via `/status/{executeId}`

executeId uuid Identifies this task.
queryPos int Query position within the scheduler.
timeout int Maximum execution time in ms until the task is terminated.

## GET /1/backends

Returns a list of all available backends with name and description.

## GET /1/status

The overall status of the system, if the vm is ready, the schedule queue size etc.

## GET /1/status/{executeId}

If the task has completed it returns the output and return code of the task. Otherwise it returns the position in the schedule.