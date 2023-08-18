## Websites and corresponding source code
* MCViNE website (https://mcvine.ornl.gov) source code: https://github.com/mcvine/mcvine.org
  - It provides a skeleton of the MCViNE website
  - Some contents of the website are automatically retrieved from [mcvine.github.io](https://mcvine.github.io/)
  - These source code are served by a web server at mcvine.ornl.gov
* The website https://mcvine.github.io is automatically hosted by github and its html code is at [the mcvine.github.io repo](https://github.com/mcvine/mcvine.github.io/). Those html code is generated from rst documentation at https://github.com/mcvine/mcvine/tree/master/docs/sphinx

## To update documentation
* Clone mcvine  and change to doc dir

  ```
  $ git clone git@github.com:mcvine/mcvine.git
  $ cd mcvine/docs/sphinx
  ```
* Update doc rst files 
* Build doc

  `make html`
* Check output in `_build/html` and when happy, git commit and push to save rst file updates
* In a different directory, clone mcvine.github.io and cd into it

  ```
  $ git clone git@github.com:mcvine/mcvine.github.io.git
  $ cd mcvine.github.io
  ```
* Update html

  `$ rsync -av /path/to/mcvine/docs/sphinx/_build/html/ ./`
* git commit and push