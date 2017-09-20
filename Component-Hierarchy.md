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
* `SessionFormContainer`
  * `SessionForm`
    * State: `session`, `errors.session`
    * Routes: Shows login form on `/`, otherwise shows logout
    * Components:
      * `UsernameField`
      * `PasswordField`
      * `LoginButton`
      * `LogoutButton` - only if logged in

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

## UploadData
  * `DataUploadContainer`
  * Route: `/dataset/new`
  * Components:
    * `DataUploadField` - Drag files in
    * `DataUploadLink` - Search computer for files

## Charts
* `ChartListContiner`
  * Route: `/charts`
  * State `entities.charts`
  * Components:
    * `ChartList`
      * `ChartListElement`

## ViewOneChart
  * `ChartContainer`
    * Route: `charts/:id`
    * State: `currentChart`
    * Components:
      * `ChartView`
      * `Tooltip` - Pops up on mouseover to show data details

## NewChart
* `NewChartContainer`
  * Route: `chart/new`
  * State: `entities.currentChart`
  * Components:
    * `DataSelect`
    * `AxesChoice`
      * `AvaliableAxes`
      * `ChosenAxes`
        * `XAxis`
        * `YAxes`
    * `ChartView`
    * `ChartOptions`
      * `Title`
      * `Type`
      * `Sort`
    * `SaveButton`

## Share
  * `ShareChartContainer`
    * Route: `/charts/share/:id`
    * State: `entities.currentChart`
    * Components:
      * `ShareForm`
        * `UserSelect`
        * `ShareButton`
