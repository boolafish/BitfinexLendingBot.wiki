# Background
The very first naive setup was using tmux to keep the bot running. However, when server fails, there would no sign. Goal here is to create an automatic alarm system so I can go and fix the problem.

# Strategy
## Lambda + Cloudwatch alarm
Move the Bot to lambda to keep it running, and setup cloudwatch alarm to send email for lamdba failure.
Pros: 
 - less maintenance, higher reliability as lambda > EC2 instance
Cons:
 - Need to make code change to make it lambda compatible
 - Need to find a way to handle config files for lambda

## EC2 + Cloudwatch alarm
Make the Bot send a healthy signal to cloudwatch, and monitor the alarm.
Pros:
 - less effort to start
Cons:
 - still need to add code to send monitor metric
