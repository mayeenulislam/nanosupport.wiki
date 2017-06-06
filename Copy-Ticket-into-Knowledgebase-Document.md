With [Issue #33](https://github.com/nanodesigns/nanosupport/issues/33) we're requested to copy ticket content into Knowledgebase Document. With **version 0.4.0** the feature was introduced.

In admin panel, on any ticket there'll be a button: <kbd>Copy to KB</kbd>.

![kb-copy-ticket-to-kb](https://user-images.githubusercontent.com/4551598/26849823-5f6bf160-4b27-11e7-8437-1da047e64049.png)

And clicking on the button, the ticket will be copied into a Knowledgebase document - on the fly. :smile: 

## Filter Hook: `nanosupport_copied_content`
A filter hook [`nanosupport_copied_content`](https://github.com/nanodesigns/nanosupport/wiki/NanoSupport-Filter-Hooks#nanosupport_copied_content) is available to dictate how the copied content would look like.