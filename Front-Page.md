# Content of the Front Page

Here, you will find all the needs for the website, how to move the code from the website, and much more! 

## The front page is divided into several containers: 

- "head" contains the title of the website that's being displayed in the browser and other important information;
- "nav" logo and navigation menu;
- "header" background picture, name of the website, and a button "Find out more";
- "call-to-action" short about us and a link to the "about" page;
- "services" what we do and a couple of links to the petition, report, news, and solution;
- "portfolio" list a "vendor of the month" with links to the "vendors" page;
- "aside" link to download the full report can be here;
- "contact" links to the contact information can be posted here;
- "footer" contribution links
- "scripts" please don't change.

## How to change it

### head
Open in editor `_includes/head.html`

Find the line `<title>Vendedores Unidos</title>`

Change the content inside `<title> </title>`

### nav
Open in editor `_includes/nav.html`

#### To change "United Vendors DC"
Find the line `<a class="navbar-brand page-scroll" href="/">United Vendors DC</a>`

Change the content inside `<a class="navbar-brand page-scroll" href="/"> </a>`

#### To change Menu items
Find the line that starts with 

`<div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">`

`<ul class="nav navbar-nav navbar-right">`

Below these lines change the name of the page between 

`<li><a href="/">[Place new name here]</a></li>`

If pages were renamed, it is important to update the links to the pages: 

`<li><a href="[Insert the link to the page here as it appears in the repo]">About Us / Sobre Nosotros</a></li>`

### header 

#### To change background picture:

Open `\_sass\_base.scss`

Inside "header" change the image used in 

`background-image: url('../img/header_1900*1267.jpg');`

[Photo by Roman Arkhipov](https://unsplash.com/@lomogee?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)

#### To change names displayed:

Open in editor `_includes/header.html`

Change the name inside:

`<h1><span style="background-color: rgba(0,0,0,.5)">[Place new name here]</span></h1>`

and the English version:

`<p><span style="background-color: rgba(0,0,0,.5)">[Place new name here]</span></p>`

#### To change the button content:

Insert new content inside: 

`<a href="#about" class="btn btn-primary btn-xl page-scroll">[New button name here]</a>`

### call-to-action

Open in editor `_includes/call-to-action.html`

Change content inside the following lines:

`<h2 class="section-heading">[New title goes here]</h2>`

`<p class="text-faded">[English description]</p>`

`<p class="text-faded">[Description in Spanish]</p>`
                
`<a href="about.html" class="btn btn-default btn-xl">[Button name]</a>`

### services

Open in editor `_includes/services.html`

#### To change title 

Find code that says:

`<div class="container">`

  `<div class="row">`

    `<div class="col-lg-12 text-center">`

      `<h2 class="section-heading">What We Do / Lo Que Hacemos</h2>`

      `<hr class="primary">`

    `</div>`

  `</div>`

`</div>`

Change the title here:

`<h2 class="section-heading">[New title here]</h2>`

#### To change services

Each block of code contains a different service, here is an example of a block and how to modify the content:

`<div class="col-lg-3 col-md-6 text-center">`

  `<div class="service-box">`

    `<i class="fa fa-4x fa-diamond wow bounceIn text-primary"></i>`

      `<h3><a href="news.html">Read Our News / Lee Nuestras Noticias</a></h3>`

  `</div>`

`</div>`

To modify name and link:

`<h3><a href="[new link here]">[Name of the service here]</a></h3>`

### portfolio

Open in editor `_includes/portfolio.html`

#### Title

Find the code block:

`<div class="container">`

  `<div class="row">`

    `<div class="col-lg-12 text-center">`

      `<h2 class="section-heading">Our Vendors / Nuestros Vendedores</h2>`

      `<hr class="primary">`

    `</div>`

  `</div>`

`</div>`

Change the title name inside:

`<h2 class="section-heading">[New name here]</h2>`

#### Vendor's profile

Each vendor has a dedicated code block like this:

`<div class="col-lg-4 col-sm-6">`

  `<a href="vendors.html" class="portfolio-box">`

    `<img src="img/portfolio/rasul_masks_650*350.jpg" class="img-responsive" alt="">`

      `<div class="portfolio-box-caption">`

        `<div class="portfolio-box-caption-content">`

          `<div class="project-name">Rasul</div>`

        `</div>`

      `</div>`

    `</a>`

`</div>`

Link to a different page:

`<a href="[Page address]" class="portfolio-box">`

Place new picture in the `img/portfolio` folder and update the picture name here:

`<img src="img/portfolio/[New picture name]" class="img-responsive" alt="">`

Change the vendor's name here:

`<div class="project-name">[Vendor's name]</div>`

### aside
### contact

### footer 
Containd contribution links