2 good starting points:

* the intermine doc on [Tool API](http://intermine.org/im-docs/docs/webapp/tool-api/tutorial)
* a tool to generate a scaffold for bluegenes tools [generator-bluegenes-tool](https://github.com/intermine/generator-bluegenes-tool), probably in need of minor updates (see PR)

note: tools [made available to others](http://intermine.org/im-docs/docs/webapp/tool-api/overview#making-new-tools-available-to-others) appear in the [tool store](http://intermine.org/intermine-user-docs/docs/admin-account/#the-tools-store) of the bluegenes application, reachable when logged in as an admin.

and here an example of a visualisation widget in bluegenes distribution:
[src/cljs/bluegenes/components/viz/cases.cljs](https://github.com/intermine/bluegenes/blob/dev/src/cljs/bluegenes/components/viz/cases.cljs)