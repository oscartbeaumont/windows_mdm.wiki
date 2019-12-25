# Windows MDM Development
I get lots of questions regarding developing Windows MDM so I thought it might be smart to set up a guide for people to follow to get a working server.

# Should you develop an MDM server?
Probably not, I say this because security and stability are extremely important. It is also a very difficult protocol to work with so expect it to take you a lot of time to build your product (although this demo and documentation should make it a bit faster than it was for me).

# Terms
- Mobile Device Enrollment (MDE)
- Mobile Device Managment (MDM)

# Handy things to know
1) The MDM server MUST NOT used Chucked-Encoding for the HTTP transport