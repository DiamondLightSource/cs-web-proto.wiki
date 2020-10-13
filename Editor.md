Developing a screen editor is out of scope for the current project. We should however keep the possibility in mind, as it is likely to be required at some point if the project continues.

Drag and drop editors for HTML do exist, the most capable of which appears to be grapesjs. However, I haven't found one that also handles absolute positioning. We might like two modes, one for relative and one for absolute positioning.

### Ideas

* A way of editing properties with a live preview
* A similar idea? https://tinacms.org/
* https://grapesjs.com/ - an excellent HTML drag and drop editor
** [grapesjs-react](https://github.com/thanhtunguet/grapesjs-react) isn't actively developed, but could give some ideas
* OpenChakra is a nice drag-and-drop editor, but works only with [Chakra UI](https://chakra-ui.com/)
* [craftjs](https://github.com/prevwong/craft.js) is a React drag-and-drop editor framework
* [blocksui](https://github.com/blocks/blocks) is a React drag-and-drop editor, but doesn't look particularly active
* [React DND](https://react-dnd.github.io/react-dnd/about) is a lower-level library that we would probably want to use
* [Webjive](https://gitlab.com/MaxIV/webjive/-/tree/develop/) has an editor, apparently built with React DND
