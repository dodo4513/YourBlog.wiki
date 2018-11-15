npm에서 require로 javascript파일을 불러오는 방법은 node에서만 사용이 가능해서 정적으로 사용하는 bower를 사용하면 될 것 같습니다.

npm install -g bower
bower install --save tui-editor
상기 2개의 command를 수행하면, toast ui에 대한 component들이 들어옵니다.

그 이후 html의 head부분에 하기를 추가하면 될 것 같은데요.
    <script src="../bower_components/jquery/dist/jquery.js"></script>
    <script src='../bower_components/markdown-it/dist/markdown-it.js'></script>
    <script src="../bower_components/to-mark/dist/to-mark.js"></script>
    <script src="../bower_components/tui-code-snippet/dist/tui-code-snippet.js"></script>
    <script src="../bower_components/codemirror/lib/codemirror.js"></script>
    <script src="../bower_components/highlightjs/highlight.pack.js"></script>
    <script src="../bower_components/squire-rte/build/squire-raw.js"></script>
    <script src="../bower_components/tui-editor/dist/tui-editor-Editor.js"></script>
    <link rel="stylesheet" href="../bower_components/codemirror/lib/codemirror.css">
    <link rel="stylesheet" href="../bower_components/highlightjs/styles/github.css">
    <link rel="stylesheet" href="../bower_components/tui-editor/dist/tui-editor.css">
    <link rel="stylesheet" href="../bower_components/tui-editor/dist/tui-editor-contents.css">

제가 추가해보았는데, spring의 정적파일관계 (WEB-INF?)를 잘 모르기 때문에 실제로는 위의 부분을 main.html이 바라보지 못하더라고요.
정적파일 확인하는 부분을 끝내면 될 것 같은데 확인 부탁드립니다.