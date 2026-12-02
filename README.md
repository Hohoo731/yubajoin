# Yuba Join!
Yuba Join! Own your discord. Really.


# What Is This ?
This application allows you to create your own Discord! Anyone can set up their own server and access it from anywhere using a computer.

# How We Can Use This?
You can use this application with ease, but there is one initial choice to make: do you want to host a server, or join one? You’ll need to decide this first. Furthermore, if you choose to host a server, you must determine what type of server it will be. All the available options are listed below, so you can proceed accordingly!

# Server Manager (Main Administrator)

Yuba Join does not provide its own servers; you set one up yourself. By doing so, you provide significant support to the community—thank you for that!

Now, let’s look at how to set it up. First, open the `server-manager.bat` file. Once opened, you will need to select an option; I plan to expand this menu with more language choices in the future, but for now, it is available only in Turkish. After accessing the menu, you will need to make another decision: will you host the server using PHP or Node.js, and share it via Tailscale? Unfortunately, it is currently not possible to create a server without using Tailscale, though I will explore ways to enable this in the future. Select option 3 if you wish to host using Node.js, or option 4 if you prefer to use PHP. If you see green text, your server has started successfully!

# Server Manager (Manages a single server)

Here, you can build your own community within a specific server—much like on Discord! You can add or remove channels, manage roles, and generally oversee the administration of your community. While we don’t currently support voice chat, I am working on developing such a system. It’s taking some time because we aim to implement a P2P (peer-to-peer) architecture, which is quite a complex task—hence the current absence of voice chat. Also, if you’d like to develop custom add-ons for this application, I’d be more than happy to implement the necessary updates to support them. After all, I’m a member of this community myself, and I’ll do everything in my power to help this application grow!

# Standard User

If you prefer not to deal with complex technical setups and simply want to join a community, here are the steps you need to follow:

1) Join the server
At the top, you will see an option labeled "Sign in with server account." Click that button.
2) You will be presented with an interface; you are currently on the registration screen. To log in, click the button labeled "Already Account? Log in!".
3) In the first field, enter the link provided to you, which will look like this: "https://{subdomain}.ts.net".
4) In the second field, enter your username. This will be the username you use within that specific server. Since there is no centralized server system, you will need to set a new username for every new server you join.
5) In the final field, enter your password. Please ensure this is a password you do not use anywhere else, as security vulnerabilities can often be exploited.
6) Click the "Create Account" button to set up your account! (Keep the application open in the background during this process.)
7) Enter the server link you were provided (it will likely look something like this: "https://{subdomain}.ts.net/join.html?server={server-id}&code={invite-code}&inviter={inviter-username}") into your web browser and copy the code that appears.
8) Bring the application back to the foreground and click the "+" button.
9) Paste the code you copied into the text box located under the heading "Join with invite code or link."
10) Click the "Join" button—you are now in the server!

Note: You will need to sign in to your server account each time you open the application.
