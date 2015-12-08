# Welcome to the eModal wiki!

## About eModal

## Quick Start

Download and link eModal.js script : 
`Ex: <script src="//mydomain.com/eModal/master/dist/eModal.min.js"></script>`

Test the integration of eModal to display a modal for alert for example.

`// Display an alert modal with default title (Attention)`
`eModal.alert('You shall not pass!');`

## Quick Usage 

### Create modal

#### Modal Alert

#### Modal confirmation

#### Modal with ajax content 

#### Modal Prompt

### Modal options

#### Modal actions examples

### Button options

#### Buttons actions examples

## Options
* Name : title
    - type : string
    - default : 'Attention'
    - description : The header title string
        - Ex : `title: 'My new modal dialog',`

* Name : message
    - type : string, DOM object or jQuery object
    - default : ''
    - description : The body message string or the HTML element. e.g.: $(selector)
        - Ex :

* Name : subtitle
    - type : string
    - default : ''
    - description : The header subtitle string. This appear in a smaller text
        - Ex :

* Name : size
    - type : string
    - default : ''
    - description : Defines the size of modal ['sm' | 'lg' | 'xl']
        - Ex : `size: eModal.size.lg,`

* Name : loading
    - type : bool
    - default : 'false'
    - description : set loading progress as message
        - Ex :

* Name : loadingHtml
    - type : bool
    - default : 'false'
    - description : set loading progress as message
        - Ex using [Font-Awesome] class (https://github.com/FortAwesome/Font-Awesome) : `loadingHtml: '<span class="fa fa-circle-o-notch fa-spin fa-3x text-primary"></span><span class="h4">Loading</span>',`

* Name : useBin
    - type : bool
    - default : 'false'
    - description : set message as recyclable
        - Ex :

* Name : css
    - type : object
    - default : 'false'
    - description : css object try apply into message body; only able if message == string
        - Ex :

* Name : url
    - type : string
    - default : ''
    - description : use ajax to get data from this url. Content need to be HTML and like common body content (like between '<body>...</body>')
        - Ex : `url: "/views/ajax_data.php",`

* Name : buttons
    - type : object
    - default : ''
    - description : Array of objects 
        - Ex : ` buttons: [ { text: 'Close', close: true, style: 'info pull-left' }, { text: 'Save',close: true, style: 'success' }],`