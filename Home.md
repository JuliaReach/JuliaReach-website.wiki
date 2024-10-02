## Setup guide

1. Install the prerequisites which include `go` and `hugo`.
   - For `hugo`, you can use the binary (see releases [here](https://github.com/gohugoio/hugo/releases/)) corresponding to the *extended* version. The version number should match the one specified by `HUGO_VERSION` in the file `netlify.toml` of this repo.
   - In MacOS you can also use the package manager: `brew install go`, `brew install hugo`.

2. Clone this repository and its submodule.

```bash
$ git clone --recursive https://github.com/JuliaReach/JuliaReach-website.git
```

3. Check that the site builds correctly with `./hugo server`. This should serve the webpage at a local domain, e.g. `http://localhost:1313/`.

## Working on the website

Update the webpage and when you are happy push to the remote repository:

1. Do `hugo serve` to ensure that the `public` folder has the latest changes.
2. `cd` to `public` and commit the changes to the `master` branch and push.
3. Go back to the `JuliaReach-website` folder and commit all files, then push. Ensure that changes to `public` are also commited.

After these changes, the website is served from the repository: https://github.com/juliareach/juliareach.github.io

---

## JuliaReach Days

- [JuliaReach Days 1 - IST Austria (July 29-Aug 2, 2019)
](https://github.com/JuliaReach/JuliaReach-website/wiki/JuliaReach-Days-1)
- [JuliaReach Days 2 - Florida, Uruguay (December 7-8, 2019)
](https://github.com/JuliaReach/JuliaReach-website/wiki/JuliaReach-Days-2)

## Useful links

- Timezones for JuliaReach devs from the [world clock meeting planner](https://www.timeanddate.com/worldclock/meetingtime.html?iso=20200908&p1=259&p2=163&p3=43&p4=155)
- Photo album for [reachability analysis](https://photos.app.goo.gl/89QsoRpT7w7vKdLa7)

## Troubleshooting

- https://stackoverflow.com/questions/9082499/custom-domain-for-github-project-pages

## Installing

- Download the binary file for the `hugo_extended` latest release from https://github.com/gohugoio/hugo/releases
- Clone the repo https://github.com/wowchemy/starter-academic
- Copy the binary `hugo_extended` to the folder `starter-academic`.
-  Run the command `$ ./hugo server`. The output should be similar to:

```julia
$ ./hugo server
Start building sites … 

                   | EN  
-------------------+-----
  Pages            | 37  
  Paginator pages  |  0  
  Non-page files   |  1  
  Static files     |  3  
  Processed images | 26  
  Aliases          |  5  
  Sitemaps         |  1  
  Cleaned          |  0  

Built in 243 ms
Watching for changes in /home/mforets/Projects/HugoAcademic/starter-academic/{assets,content,data,static}
Watching for config changes in /home/mforets/Projects/HugoAcademic/starter-academic/config.toml, /home/mforets/Projects/HugoAcademic/starter-academic/config/_default, /home/mforets/Projects/HugoAcademic/starter-academic/go.mod
Environment: "development"
Serving pages from memory
Running in Fast Render Mode. For full rebuilds on change: hugo server --disableFastRender
Web Server is available at //localhost:1313/ (bind address 127.0.0.1)
Press Ctrl+C to stop
```

## Hugo Academic resources

- [Official documentation](https://wowchemy.com/docs/)
- [Demo page](https://academic-demo.netlify.app/)
- [Hugo template repo](https://github.com/wowchemy/starter-academic)
- [Customizing fonts](https://wowchemy.com/docs/customization/#custom-theme).
    - Free web [Google Fonts](https://fonts.google.com/).
- https://varmara.github.io/post/2019-01-15-deploying-a-hugo-based-website-on-github-user-pages/
- https://gohugo.io/hosting-and-deployment/hosting-on-github/
- https://www.creartuavatar.com/

## Blogging

- https://discourse.julialang.org/t/adding-your-blog-to-juliabloggers/50128/8

## Web apps

- https://github.com/plotly/Dash.jl

## Other websites

- https://biojulia.net/
- https://yaoquantum.org/
- https://turing.ml/dev/

## Crowd funding

- https://opencollective.com/
- https://triplebyte.com/

## Images

- Reducing the size of a pdf:
   - `ghostscript -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/prepress -dNOPAUSE -dQUIET -dBATCH -sOutputFile=sdof_flowpipe_discretization_prepress.pdf sdof_flowpipe_discretization.pdf`  
     variable name (can be put in a bash script):  
    `ghostscript -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/prepress -dNOPAUSE -dQUIET -dBATCH -sOutputFile="$1_v2" $1`
   - https://askubuntu.com/questions/113544/how-can-i-reduce-the-file-size-of-a-scanned-pdf-file

## Creating a post with a jupyter notebook

- https://wowchemy.com/docs/import/jupyter/

- Create a new post with hugo:
`hugo new  --kind post post/my-post`
- Convert notebook to Markdown
`jupyter nbconvert Untitled.ipynb --to markdown --NbConvertApp.output_files_dir=.`
or in the notebook use File > Download as > Markdown
- Move the resulting files to the folder in /JuliaReach-website/content/post/my-post
- Use `cat notebook.md | tee -a index.md`
- Edit metadata in `index.md`
- Remove notebook.md

