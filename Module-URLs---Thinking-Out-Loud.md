This is more of a rambling right now as I'm getting to the point where I need to decide on how a URL with a module will look. So here goes.

By default, URLs in revIgniter are designed to be search-engine and human friendly. Rather than using the standard "query string" approach to URLs that is synonymous with dynamic systems, revIgniter uses a segment-based approach.

Adding in hierarchal Modules may appear to complicate URLs. But they really don't have to. Here's how (I think) they work.

Standard revIgniter recipe:

`example.com/controller/handler/ID`

1. The first segment represents the controller script that should be invoked.
2. The second segment represents the controller handler, that should be called.
3. The third, and any additional segments, represent any variables that will be passed to the controller.
These segments are not, as one might think, bound to specific parameters of any handlers.

revIgniter HMVC Modules recipe:

`example.com/module/[controller]/handler/ID`

1. The first segment represents the Module.
2. The second segment represents the controller script that should be invoked and is optional. If omitted, there must be a controller in either module/controllers OR application/controllers named the same as the module.
3. The third segment represents the controller handler, that should be called.
4. The fourth, and any additional segments, represent any variables that will be passed to the controller.
These segments are not, as one might think, bound to specific parameters of any handlers.
The URI Library and the urlHelper contain handlers that make it easy to work with your URI data. In addition, your URLs can be remapped using the URI Routing feature for more flexibility.
