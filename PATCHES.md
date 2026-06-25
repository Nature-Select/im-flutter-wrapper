## Local patches

Base package: `rongcloud_im_wrapper_plugin` `5.32.5` from pub.dev.

This vendored copy keeps the official Flutter wrapper behavior and adds a
minimal bridge for ordinary private/group message modification callbacks:

- Android registers `IRongCoreListener.MessageModifiedListener`.
- iOS registers `RCIMClientReceiveMessageDelegate`.
- Native callbacks send modified `messageUIds` to Dart through
  `engine:onRemoteMessageModified`.

The app layer fetches the updated message by UID through the existing wrapper
API before updating UI state.
