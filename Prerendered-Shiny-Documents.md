# Prerendered Shiny Documents

## Overview

The traditional way to add Shiny components to an R Markdown document is through the use of `runtime: shiny`. This method provides a very straightforward development experience (you can use Shiny UI and server functions anywhere you like within the document). However, because it requires a full document render for each end user browser session it can perform poorly for documents that don't render quickly.

Ideally, we could have interactive documents that are prerendered (i.e. render/knit a single time *prior to* their deployment) and as a result be very quick to load. It would also be beneficial to extend the notion of prerendering to data, so that expensive data import and manipulation tasks could be done up front and not slow down startup and load times.

To address these requirements a new `runtime: shiny_prerendred` mode is currently under development. This document describes how to use `runtime: shiny_prerendered`. You can follow along and try it out by installing the development version of the [rmarkdown](http://rmarkdown.rstudio.com) package:

```r
devtools::install_github("rstudio/rmarkdown")
```

If you are running RStudio you should also download the daily build of RStudio (v1.0.102 or later) as it includes features that allow you easily run and preview `runtime: shiny_prerendered` documents within the IDE. Download links for the daily build are here: [Ubuntu](https://s3.amazonaws.com/rstudio-dailybuilds/rstudio-1.0.102-amd64.deb), [Mac OS X](https://s3.amazonaws.com/rstudio-dailybuilds/RStudio-1.0.102.dmg), [Windows](https://s3.amazonaws.com/rstudio-dailybuilds/RStudio-1.0.102.exe)

## Execution Contexts

The execution of documents with `runtime: shiny_prerendered` is divided into two main contexts:

1. **Rendering**. This is the traditional `rmarkdown::render` step that includes using knitr to execute R code chunks and pandoc to generate an HTML document. This step is also used to generate Shiny UI elements (i.e. code traditionally included in a Shiny `ui.R` file).

2. **Serving**. This is the code that runs when the interactive document is served, and includes Shiny server code (i.e. code traditionally included in a Shiny `server.R` file).

This is conceptually no different than the two execution contexts that all Shiny applications have (UI and server), the main practical distinction being that all UI and server code is included within the same R Markdown source file. 

Here's a simple example:

    ---
    title: "Hello Prerendered Shiny"
    output: html_document
    runtime: shiny_prerendered
    ---

    ```{r, echo=FALSE}
    sliderInput("bins", "Number of bins:", min = 1, max = 50, value = 30)
    plotOutput("distPlot")
    ```

    ```{r, context="server"}
    output$distPlot <- renderPlot({
      x <- faithful[, 2]  # Old Faithful Geyser data
      bins <- seq(min(x), max(x), length.out = input$bins + 1)
      hist(x, breaks = bins, col = 'darkgray', border = 'white')
    })
    ```

The output from normal R Markdown chunks with no `context` attribute creates the document's content and Shiny UI. R Markdown chunks with the `context="server"` attribute create the Shiny server. Note that you can have as many `context="server"` chunks as you like within your document, enabling you to locate server code in immediate proximity to it's related UI code.

Normal chunks that create the UI are processed during `rmarkdown::render`, and can therefore execute prior to the deployment of your document. This means that unlike with `runtime: shiny`, the time required to render your document does not impact the startup or load time of the document for end users.

## Shared Setup Code

Conventional Shiny applications can include a `global.R` file to define code which is shared between the UI and server. You can accomplish the same thing within `runtime: shiny_prerendered` documents by adding the `context="setup"` attribute to an R code chunk. Code within the chunk will be executed both during render and during the startup of the Shiny server. For example:

    ```{r, context="setup", include=FALSE}
    # load libraries
    library(dplyr)
    
    # set options/configuration
    knitr::opts_chunk$set(echo = FALSE)
    
    # load data
    dataset <- import_data("data.csv")
    dataset <- sample_n(dataset, 1000)
    ```

## Prerendered Data

The loading and manipulation of data often dominates the startup time of Shiny applications. Since `runtime: shiny_prerendered` documents are executed in two phases (the initial render and then the serving of the document to users) we can perform the expensive data manipulations during rendering and then simply load the data when starting up the application. This extends the concept of "prerendering" from document content and user-interface elements to data.

You can define prerendered data by adding the `context="data"` attribute to an R code chunk. The chunk will be executed during render and any R objects it creates will be saved to an .RData file, which will then be loaded during Shiny server startup. For example, we could take the the setup chunk illustrated above and factor out the data loading into it's own chunk:

    ```{r, context="data", include=FALSE}
    # load data
    dataset <- import_data("data.csv")
    dataset <- sample_n(dataset, 1000)
    ```

Note that R objects created within a `context="data"` chunk are available to both the UI rendering and server contexts.

### Knitr Caching

You can further improve the performance of data rendering by adding the `cache=TRUE` attribute to the data chunk. This will cause the code chunk to be re-executed only when required. For example:


    ```{context="data", cache=TRUE, cache.extra=file.info("data.csv")$mtime, include=FALSE}
    # load data
    dataset <- import_data("data.csv")
    dataset <- sample_n(dataset, 1000)
    ```

For the above example the cache will be invalided if either the code in the chunk changes or the modification time of the "data.csv" file changes (this is accomplished using the `cache.extra` option).

You can also invalidate an existing cache by removing the `_cache` directory associated with your R Markdown document. There are many additional options available for controlling caching behavior, see the [knitr caching](http://yihui.name/knitr/demo/cache/) documentation for details.

## Server Startup

We've discussed the two main execution contexts (rendering and serving) as well as some hybrid contexts used for shared code and data. There is one additional context (`context="server_start"`) which may be useful depending on your requirements. 

The `server_start` context executes once when the Shiny document is first run and is *not* re-executed for each new user of the document. This makes it ideal for setup code and data loading, and in fact the `setup` and `data` contexts above are just alternative means of adding code to the `server_start` context. 

You can add your own startup code explicitly by including chunks with the `context="server_start"` attribute:

    ```{r, context="server_start"}
    library(DBI)
    db <- dbConnect(...)
    ```

Many use cases for the `server_start` context are already handled by the `setup` and `data` contexts, however there are other tasks better suited to `server_start`, including:

1. Establishing shared connections to remote servers (e.g. databases, Spark contexts, etc.).

2. Creating reactive values intended to be shared across sessions (e.g. with [reactivePoll](http://shiny.rstudio.com/reference/shiny/latest/reactivePoll.html) or [reactiveFileReader](http://shiny.rstudio.com/reference/shiny/latest/reactiveFileReader.html)).

## Complete Example

Here's a complete example of a [flexdashboard](http://rmarkdown.rstudio.com/flexdashboard) implemented with `runtime: shiny_prerendered`:

    ---
    title: "Old Faithful Eruptions"
    output: flexdashboard::flex_dashboard
    runtime: shiny_prerendered
    ---
    
    ```{r, context="setup", include=FALSE}
    library(dplyr)
    knitr::opts_chunk$set(echo = FALSE)
    ```
    
    ```{r, context="data", include=FALSE}
    faithful_data <- sample_n(faithful, 100)
    ```
    
    Column {.sidebar}
    -------------------------------------------------------------
    
    ```{r}
    selectInput("n_breaks", label = "Number of bins:",
                  choices = c(10, 20, 35, 50), selected = 20)
    
    sliderInput("bw_adjust", label = "Bandwidth adjustment:",
                min = 0.2, max = 2, value = 1, step = 0.2)
    ```
    
    Column
    -------------------------------------------------------------
    
    ### Geyser Eruption Duration
    
    ```{r}
    plotOutput("eruptions")
    ```
    
    ```{r, context="server"}
    output$eruptions <- renderPlot({
      hist(faithful_data$eruptions, probability = TRUE, 
           breaks = as.numeric(input$n_breaks),
           xlab = "Duration (minutes)", main = "Geyser Eruption Duration")
      
      dens <- density(faithful_data$eruptions, adjust = input$bw_adjust)
      lines(dens, col = "blue")
    })
    ```
    
## Execution Flow

Now that we've seen some examples of the various contexts at work it's worth a re-cap of the overall execution flow for `runtime: shiny_prerendered`. There are two distinct phases of execution: 

1. **Rendering** (call to `rmarkdown::render` done offline before a document is deployed); and

2. **Serving** (code that runs as the back-end of the document when it's deployed to end users)

Chunks are handled during the **rendering** phase as follows:

1. All chunks execept ones with `context="server"` and `context="server_start"` are executed.

2. Chunks are executed in the order in which they appear within the document.

Chunks are handled within the **serving** phase as follows:

1. Chunks with `context="setup"`, `context="data"`, and `context="server_start"` are processed (note that `context="data"` chunks are not actually executed, rather, the data they created during the rendering phase is loaded). These chunks are processed in the order in which they appear in the document.

2. Chunks with `context="server"` are executed, also in the order in which they appear in the document.

If you are accustomed to thinking about Shiny applications in terms of ui.R and server.R here's how `runtime: shiny_prerendered` maps to the way code is executed in those files:

**ui.R**

    context="setup"
    context="data"
    
    Other non-server chunks


**server.R**

    context="setup"
    context="data"
    context="server_start"

    function(input, output, session) {
      context="server"    
    }


















