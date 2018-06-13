Adapted from information in Hadley Wickham's [R Packages book](http://r-pkgs.had.co.nz/).

Below is a template for new ingest functions. Item inside ** should be updated by the function author.

```r
#' Ingest *sensor/manufacturer/web data source* data 
#'   
#' \code{*function_name_here*} ingests data from *include information about the data source including manufacturer, sensor name, file extension, version information etc* \strong{All ingest functions use the source file name as an identifying column to track provenance and relate data and metadata read from files.}
#' 
#' *Details of parameter arguments and returned values and header information should be specified here.*
#'
#' @param *parmeter.name The parameter description should include accepted class (numeric, logical, etc.) and refer to the Details section if more explanation is required*
#' @param header.info A logical indicating if header information is written to a separate data frame
#' @param header.info.name A character indicating the object name for the metadata data.frame. *Should default to data_description_header*
#'
#' @return *Specify what this function returns. Ingest functions should return a data.frame. Provide any description of the data that may be necessary.*
#'
#' @export
#'
#' @examples
#' *Provide an example using a sample file added to inst/extdata*

ingest_*data_description*() <-
  function(*parameter.name*, header.info = TRUE, header.info.name = "*data_description*_header"){
  *Import Function Code*
}
```