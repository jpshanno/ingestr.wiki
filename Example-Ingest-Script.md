## Create an ingest function
1. Fork this repository
1. Copy the template below into a blank R script
2. Update items surrounded by asterisks (*). If a data file does not include non-data header information the `header.info` and `header.info.name` parameters can be removed.
    - The input data source must be appended as a column to the data and header information in a column named "input_source"
3. Save the script as function_name.R in the R folder
4. Create and run tests for your function
5. Follow [contributing guidelines](https://github.com/jpshanno/ingestr/blob/master/CONTRIBUTING.md) and submit a pull request to incorporate your function

```r
#' Ingest *sensor/manufacturer/web data source* Data 
#'   
#' \code{*function_name_here*} ingests data from *include information about the data source 
#' including manufacturer, sensor name, file extension, version information etc* \strong{All 
#' ingest functions use the source file name as an identifying column to track provenance 
#' and relate data and metadata read from files.}
#' 
#' *Details of parameter arguments and returned values and header information should be 
#' specified here.*
#'
#' @param *parmeter.name The parameter description should include accepted class (numeric, 
#'      logical, etc.) and refer to the Details section if more explanation is required*
#' @param header.info A logical indicating if header information is written to a separate data frame
#' @param header.info.name A character indicating the object name for the metadata data.frame. *Should 
#'      default to header_data_description*
#'
#' @return *Specify what this function returns. Ingest functions should return a data.frame. Provide 
#'      any description of the data that may be necessary.* If header.info = TRUE a data.frame is 
#'      created in the parent environment of the function.
#'
#' @export
#'
#' @examples
#' *Provide an example using a sample file added to inst/extdata*

ingest_*data_description* <-
  function(*parameter.name*, 
            header.info = TRUE, 
            header.info.name = "header_*data_description*"){
  *Import Function Code*
  }
```

Adapted from information in Hadley Wickham's [R Packages book](http://r-pkgs.had.co.nz/).