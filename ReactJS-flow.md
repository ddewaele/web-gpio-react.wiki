When the initial screen is loaded the following happens : 

- ++ BoardSelection - componentDidMount
- ++ BoardSelection - getting new data
- ++ BoardSelection - render
- ++ Board - render
- ++ Board - componentDidMount

When selecting a board the following happens

- ++ BoardSelection - change ... sending event
- ++ Board - BOARD_SELECTION received
- ++ BoardSelection - render
- ++ Board - render
- ++ Board - render
- ++ DetailPane - componentDidMount
- ++ GpioDiv - componentDidMount
- ++ GpioDivList - componentDidMount
- main.js:38 Found board UDOO Neo
