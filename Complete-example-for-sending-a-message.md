This is a simple, but complete example for sending a message to a Slack channel with the SlackAPI library. 

Note that all calls to the API are implemented asynchronous using the callback pattern. This example therefore includes some basic event handling to ensure the API response can be processed.

```C#
using System;
using System.Threading;
using SlackAPI;

namespace TestingSlackAPI
{
    class Program
    {
        
        // needed to wait for callback method
        AutoResetEvent stopWaitHandle = new AutoResetEvent(false);

        // callback for PostMessage - will be called when message sending is complete
        private void callback(PostMessageResponse obj)
        {
            if (obj.ok)
            {
                Console.WriteLine("Message sent successfully");
            }
            else
            {
                Console.WriteLine("Message sending failed. error: " + obj.error);
            }
            
            // notify that callback is complete
            stopWaitHandle.Set();
        }

        public void Run()
        {
            // instantiate a new Slack Client by proving a token
            var token = "YOUR-TOKEN";
            var client = new SlackClient(token);

            // send simple message to channel
            var channel = "my_channel";
            var text = "hello world";
            client.PostMessage(callback, channel, text);

            // wait for callback to complete
            stopWaitHandle.WaitOne(); 
        }

        static void Main(string[] args)
        {
            // intantiate main class and start execution by calling its Run() method
            var p = new Program();
            p.Run();

            Console.ReadKey();
        }
    }
}
```

