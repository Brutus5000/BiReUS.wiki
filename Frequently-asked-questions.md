#### Does it actually work in real world?
BiReUS was initially developed and tested as the new patching mechanisms of game mods on www.faforever.com with a main repository total size of ~3 GB in ~60 versions. Until better test data is available, every official release will be tested against the whole repository.

#### Why should I use BiReUS when I can use git?
This depends on your use case. If your repositories only consist of text files, git is definately the right choice for you. As soon as you start to add and change binary files, the tables start to turn. Git doesn't handle binary files very well and comprossed files even worse. Furthermore, cloning a git repo loads the whole repository on the users hard disk, whether he needs it or not.

BiReUS offers more flexibility. Only the current repo version plus all downloaded patches are stored on the user disk. The patches would be disposable in case of more space required. If the user only requires a few versions, BiReUS is probably the better choice for you.