**10:00am meeting this time!**

Attending:
- @jonludlam
- @Octachron
- @Jules
- @lpw25

Actions from previous meeting
-----------------------------

- @avsm to investigate odig issue on docs.mirage.io
@jonludlam to take over

- @avsm to add toplevel support to merlin's roadmap
Lots of discussion about editor support for code fragments inside comments - should we have external files that are included, or should merlin understand toplevel fragments in
comments? @avsm on the side of including external files, @lpw25 mentions that lots of people in JS write toplevel expect-style tests. @lpw25 points out that mdx can now support testing of code fragments inside of comments in mli files:

https://github.com/realworldocaml/mdx/pull/206

Not enabled by default in JS because there is a worry about it being very slow. @lpw25 suggests completing this feature before starting a new feature.

Agreement that these are targetting different scale things - larger scale examples should be external - small things inline seems fine.

Need some dune integration to promote mli files.

- @jonludlam to find out status of dune build @doc supporting external libs

Not done

- @avsm to post on discuss about plans for replacing ocamldoc plugins

@jonludlam to take this one on

Agenda
------

### Progress report of ongoing activities

- Model rewrite

PR: https://github.com/ocaml/odoc/pull/439

merge this - with 'slow=false' off.

- LaTeX backend

PR: https://github.com/ocaml/odoc/pull/441

works well to build the standard library, needs some testing on
other libraries.

- Memory usage



### Reference driver

It will be useful to have a 'reference driver' to show how odoc should be invoked, especially as that will be changing in the near future.

### Replacing ocamldoc

Driving the build of the manual

mld files / drivers mess - 2 level hierarchy vs flat

odig works at the opam level not the ocamlfind level

package -> library

@jonludlam to write up packages/libraries/everything



