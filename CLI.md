## build

Limited to: nothing.

Builds your FXG project in the folder provided in config.yml.

Usage:
`fxg build [PATH] [--start]`

where

`PATH` = optionally, the project you want to build
`--start` = if provided, starts a server

## new

Limited to: `developer`.

Creates a new project in the folder provided.

`fxg new <FOLDER>`

where


`FOLDER` = the name of the project

## get-theme

Limited to: `developer`.

Downloads a theme. Automatically converts gist.github.com to raw.githubusercontent.com URLs.

Usage:
`fxg get-theme <URL> [PATH]`

where

`URL` = the url for the theme you want to download.

`PATH` = optionally, the path of the project you want to download the theme to.

## page

Limited to: `developer`.

Creates a new page.

Usage:
`fxg page <NAME> [PATH]`
where

`NAME` = the name of the page

`PATH` = optionally, the path of the project you want to create the page in.

## vomit-debug

Limited to: `contibutor`

Usage:
`fxg vomit-debug <PAGE> -o <OUTPUT>`

where

`PAGE` = the page you want the lexer information of.

`OUTPUT` = the file where this information will get saved.