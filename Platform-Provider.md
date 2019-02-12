# What is the platform provider?

Board takes advantage of multi-threading that is available in many Java platforms. Your application **may want to customize how Board uses threads to execute various tasks**. For example, in Android you would rather want to use a looping `HandlerThread` instead of the regular `Thread`.

The `BoardPlatformProvider` declares all the types of tasks that may be used in your application - `COMPUTER_TASK` and `GAME_EVENT_TASK`.

* **Computer Tasks**: This task is executed whenever a computer-player receives its turn. The computer will execute its analysis and decision-making in this task.

* **Game Event Task**: This task is executed whenever a event is fired from within the `Board` library.

## Non-threading platform provider

If you do not want to make use of multi-threading due to its complexity or any other reason - you can use this example of a platform provider.

    public class CustomPlatformProvider {

        public void runComputeIntensiveTask(String taskName, Runnable taskExec) {
            taskExec.run();// run on this thread now
        }

        public void runComputeIntensiveTaskAfter(int ms, String taskName, Runnable taskExec) {
            throw new UnsupportedOperationException("Your application doesn't need to implement this, " +
                "unless you use another Board game library like Board.Permainan, which makes use of the " +
                "delayed execution method");
        }
    }

## Single dedicated thread platform provider

    public class CustomDedicatedPlatformProvider {

        private final ExecutorService ppService = ExecutorService.newSingleThreadExecutor();        

        public void runComputeIntensiveTask(String taskName, Runnable taskExec) {
            executor.submit(taskExec);
        }

        public void runComputeIntensiveTaskAfter(int ms, String taskName, Runnable taskExec) {
            final java.util.Timer delayWatch = new java.util.Timer();
            delayWatch.schedule(new java.util.TimerTask() {
                @Override
                public void run() {
                    ppService.submit(taskName);
                    delayWatch.cancel();
                }
            }, ms);
        }
    }

## Android platform provider

For the Android platform, I recommend you to use the `HandlerThread` and start them up at construction. In the initial task - 

* Prepare the looper

* Construct a new handler on that thread

* Start the looper

To execute a task on that thread, just use `handler.post` and `handler.postDelayed`.

## Dedicated model

For high performance board games, you may want to use a `HashMap` to store all threads for each type of task.

# Registering your platform provider

You must pass your platform-provider while constructing any `BoardGame` (or its children), so that any `NullPointerException` do not arise whenever a certain task is to be executed off the main thread (or UI thread).

Another option is to set the **default provider** in the `BoardGame` class.

    BoardGame.setDefaultProvider(new YourAppProvider());

