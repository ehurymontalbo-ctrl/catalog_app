# Car Parts Catalog App

## Layout & Breakpoints
This application uses an adaptive layout to display car parts across mobile, tablet, and desktop screen sizes. On narrow screens (below 600px), a single-column `ListView` (`ProductTile`) maximizes vertical scanability so users can read thumbnails, part names, categories, and prices without horizontal crowding. As the viewport widens past 600px into tablet widths, the layout transitions into a 2-column grid (`ProductCard`) to make better use of horizontal space, and expands into a 3-column grid above 900px on wide desktop screens so multiple items can be compared at a glance.

## Screenshots
- **List Layout:** ![List Layout](screenshots/list_layout.jpg)
- **Two-Column Grid:** ![Two-Column Grid](screenshots/two_column_grid.jpg)
- **Three-Column Grid:** ![Three-Column Grid](screenshots/three_column_grid.jpg)
- **Detail Screen:** ![Detail Screen](screenshots/detail_screen.jpg)
- **Dark Mode:** ![Dark Mode](screenshots/dark_mode.jpg)