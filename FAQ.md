## How do you change the primary colour?

- Open [`./html/cv.yaml`](../tree/master/html/cv.yaml#L2-L4) and change the `primaryColour` to another RGB colour


## How do you change the contents of the PDF?

- Open [`./html/cv.yaml`](../tree/master/html/cv.yaml) and start typing

--

## How do you change the number of columns displayed in the Expertise section?

- Open [`./includes/config.inc.php`](../tree/master/includes/config.inc.php#L3) and adjust the `COLUMNS_EXPERTISE` constant


## How do you change the number of rows displayed in the Professional Development section?

- Open [`./includes/config.inc.php`](../tree/master/includes/config.inc.php#L6) and adjust the `ROWS_PROFESSIONAL_DEVELOPMENT` constant

## How do you display a profile picture?

- Open [`./includes/config.inc.php`](../tree/master/includes/config.inc.php#L9) and change `SHOW_PROFILE_PICTURE` to `true`
  - Remember to populate `basics->picture` in [`cv.yaml`](../tree/master/html/cv.yaml#L8) with a link to an image


## How do you switch from generating a PDF to viewing as a web page?

- Open [`./includes/config.inc.php`](../tree/master/includes/config.inc.php#L12) and change `PDF_MODE` to `false`

--

## Does this project conform to a CV schema?

- Yes it conforms to [JSON Resume](https://jsonresume.org/schema/)