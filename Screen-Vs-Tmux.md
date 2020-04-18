Tmux short for Terminal Multiplexer allows you to manage multiple Terminal sessions simultaneously instead of just one. You can easily switch between multiple programs from a single Terminal. It is really helpful when you are engaged in a complex project that requires several Terminals. With Tmux, you can attach and detach sessions when required. This allows to keep running the processes on servers without interrupting any task. 

Easily customizable, you can change the look and behaviour of your Tmux environment
    •  Highly configurable, you can manually add custom configuration for different features
    •  It’s key feature is it windows that are like tabs in browsers.
    •  Each window is like a separate Terminal whereby different commands can be run at the same time.
    •  It facilitates several windows and panes in a single Terminal window.
    •  Maintains windows and panels in a session (that stays active even when the network is disconnected)
    •  It supports both Emacs and Vim shortcuts
    •  Offers a wide range of shortcut keys which can be very helpful for regular use of applications.
    •  Can detach the Terminal interface without disrupting the service running in the background and re-attach it when required.
So far Tmux seems to be the better bet, however, it does have a few features missing as far as PHPgsm is concerned, let’s look at the features of GNU Screen.

    • Keeps programs and scripts running even when the network get disrupted.
    • Detach and re-attach to a Terminal session from various sites.
    • Carry out a long running program without keeping an active shell session.
    • Allows to share the session with other users
    • Splitting the Terminal window horizontally and vertically
    • Offers a wide range of shortcut keys
    • Allows Terminal logging to a file
    • Opens a Terminal as an Apache user

As far as PHPgsm is concerned screen is a better fit for the following reasons :-
    1. Terminal logging allows the game sever logs to be switched off, which makes it easier to prune & tidy up the log files
    2. Opening a Terminal as an Apache user allows game servers to run as a user rather than the standard Apache user, which allows allows the user to have access to the game server directories 