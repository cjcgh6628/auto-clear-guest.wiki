# Introduction
The tool is used to acquire daily-updated WiFi password from an internal website then push it to my mobile automatically.

# Summary Design
The tool can achieve the function in a flow.
1. Capture latest password from the internal website
2. Call a service to publish the password to my mobile

# Detailed Design
Here to elaborate the summary design in detail, which must be changed much more frequently because of any extension in my mind.
## Capture Password
Currently what I'm thinking of is resort to Selenium. Programs based on Selenium WebDriver can automate browsers very easily. Another choice would be PhantomJS.

## Publish Password
An email with the password sent to my own mailbox must be the most direct way.