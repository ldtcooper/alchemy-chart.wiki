# Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `Header`
    * `NavBar` - Only if user is logged in
    * `MainPage`
    * `Footer`

## Header
* `LogoLink` - Logo contains link to homepage
* `SessionButtonsContainer`
  * `SessionButtons`
    * State: `session`

## NavBar
* `NavButtonContainer`
  * `Datasets`
    * Route: `/datasets`
  * `UploadData`
    * Route: `/datasets/new`
  * `NewChart`
    * Route: `/charts/new`
  * `YourCharts`
    * Route: `/charts`

## Footer
  * `SocialMediaButtonsContainer`
    * `LinkedIn` - Link to my LinkedIn
    * `GitHub` - Link to my Github
  * `Authorship` - "Created by Logan Cooper"

**NB:** All other components rendered under MainPage

## Datasets
* `DatasetListContiner`
  * Route: `/datasets`
  * State `entities.datasets`
  * Components:
    * `DatasetList`
      * `DatasetListElement`

## Charts
* `ChartListContiner`
  * Route: `/charts`
  * State `entities.charts`
  * Components:
    * `ChartList`
      * `ChartListElement`

## NewChart
