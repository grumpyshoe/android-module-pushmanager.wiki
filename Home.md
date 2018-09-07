Welcome to the Pushmanager wiki!

# Troubleshooting

## Compiling error
If your app doesn't compile after adding this library, please check your dependencies for other play-service packages and update them to the newest version.

## No Notification in Statusbar
Since Android O, a notification is only shown if a corresponding channel has been created by the app itself.
So if you see the message "Message reveived" in Logcat but no Notificatoin appears then maybe you've missed to create those channels?
See the example implementation in module 'sample' (MainActivity, 114).