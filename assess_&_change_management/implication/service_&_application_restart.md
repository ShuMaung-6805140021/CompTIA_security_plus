A restart means stopping a running service or application and starting it again. Administrators may need to restart something after changing its configuration, installing updates, or troubleshooting a problem.

1. Service restart

- A service restart means stopping and starting a background service that provides a particular function to the operating system or other applications.
- A service usually runs in the background without requiring a user to open it manually.

Example: SSH service on Linux

- Suppose an administrator changes the SSH server configuration. The administrator restarts the SSH service so the new settings can take effect.
- sudo systemctl restart ssh

- On some Linux distributions, the service name is sshd instead:
- sudo systemctl restart sshd

Other examples of services include:

- DNS service
- Web server service
- Database service
- DHCP service

## Technical implication: Restarting a service may temporarily interrupt the functions it provides. If the service fails to start, dependent applications may stop working.

2. Application restart

- An application restart means closing and starting an application again so that it can reload its configuration, apply updates, or recover from a problem.

## Example: Web application

- A company updates its web application's configuration. The administrator restarts the application to apply the new settings.
- Other examples include:
- Restarting a browser after an update.
- Restarting a business application after changing its configuration.
- Restarting a web application after deploying new code.

## Technical implication: Users may lose unsaved work or temporarily lose access to the application.

3. How they relate to downtime
   Imagine a company updates its web server.

- 1.The administrator stops the web server service.
- 2.The administrator installs the update.
- 3.The administrator restarts the service.
- 4.The administrator checks that the website works correctly.

During the restart, the website may be temporarily unavailable. This interruption is downtime.

A service restart focuses on a background service, while an application restart focuses on restarting an application. Some applications run as services, so the two can overlap.

Security+ Exam Tip:
Plan restarts carefully because they can affect system availability, interrupt users, and cause downtime.
