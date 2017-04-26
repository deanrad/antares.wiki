![Antares Chord Diagram](https://s3.amazonaws.com/www.deanius.com/AntaresChordDiagram.png)

Renderers are sync or async, depending only upon how subscribed. They can return an Observable which may be canceled, if subscribed in certain fashions (eg with `switch`)
