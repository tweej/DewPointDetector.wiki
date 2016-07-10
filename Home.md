Welcome to the DewPointDetector wiki!

It's currently summer, so it's hot and humid! I don't have a love for cold weather more than the average person, but I especially dislike being hot and sweaty. Where I live, humidity (not just temperature) is the reason it feels nasty to be outside most of the time during the summer. Having taken several recent trips out west, I don't mind hot and dry, just hot and humid. So I wrote this tool to alert me when the forecast calls for a comfortable dew point. For me, that's anything below 60 degrees during the summer. The tool looks at the forecast in my area as far as 10 days in to the future, and sends me an email if the minimum dew point for any day is less than my threshold.

I have so much time off from work stored up that I'm going to start taking off days that have nicer forecasts. Hopefully this tool will help me pick the right days.

The program uses the [Weather Underground API](https://www.wunderground.com/weather/api/) which provides weather data in the JSON format. It reuses some software I wrote for my [automatic garden irrigation system](https://github.com/tweej/IrrigationControl) (which I have not released). A configuration file is used to establish a dew point threshold, API key, location, forecast duration, and email sender, recipient, and subject. [Only Gmail recipients are currently supported](https://support.google.com/a/answer/176600?hl=en), and will likely require that you white list the sending address you configure to [avoid having the emails sent to the Spam folder](http://blog.simplelists.com/make-sure-real-emails-dont-get-sent-to-spam-gmail-2015/).

In the future, I may experiment with other methods for determining what makes a forecast nice. For example, a dew point of 65 degrees with a temperature of 75 degrees would be very comfortable. However I wanted to start with something simple for the rest of this summer.

The program is set to run every day at noon via a linux cron job on my Beagle Bone Black:

0 12 * * * /home/ubuntu/DewPointDetector/build/dewpointdetector /home/ubuntu/DewPointDetector/config.xml