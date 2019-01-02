# Background
The very first naive setup was using tmux to keep the bot running. However, when server fails, there would no sign. Goal here is to create a automatic alarm system so I can go and fix the problem.

# Strategy
## Lambda + Cloudwatch alarm
Move the Bot to lambda to keep it running, and setup cloudwatch alarm to send email for lamdba failure.

## EC2 + Cloudwatch alarm
Make the Bot send a healthy signal to cloudwatch, and monitor the alarm.
