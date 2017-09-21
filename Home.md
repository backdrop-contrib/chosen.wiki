# Welcome to the chosen wiki!

## ACCESSIBILITY CONCERN

There are accessibility problems with the main library as identified here:
  https://github.com/harvesthq/chosen/issues/264

## TROUBLE SHOOTING

  How to exlude a select field from becoming a chosen select.
    - go to the configuration page and add your field using the jquery "not"
      operator to the textarea with the comma seperated values.
      For date fields this could look like:
      `select:not([name*='day'],[name*='year'],[name*='month'])`
