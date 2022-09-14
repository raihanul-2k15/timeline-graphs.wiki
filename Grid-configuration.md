Grid is independent of drawInfo and is used between extensions and logical components. Its functions are relatively wide, mainly including:

-   Control some (default) behaviors of extensions and logical components, such as setting the width of the Canvas in timeline.apply(), and controlling the size of a single move of the EvnetAxis in ConflictFixer
-   Participate in the calculation of the `drawInfo` of the leaf Component, such as `grid.axisWidth` directly becoming `aaxisBody.width`

Grid does not exist in leaf Component. If the leaf Component wants to use the information in the Grid, it should use drawInfo, and the parent node assigns the Grid to the drawInfo of the leaf node.

The main purposes of designing Grid are:

-   Can quickly change some behaviors of Short Night
-   It is possible to derive multiple sets of themes from one set of themes. For example, a theme can change the color of the theme, draw the size of the picture, etc. by changing the information in the Grid

For leaf Component, `drawInfo` represents all the information of this Component, and for logical Component, `Grid` + `drawInfo` can represent all the information of a logical Component.
