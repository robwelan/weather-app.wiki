This basic error slipped through the cracks.

Inside engine/tools.js, find 'getDateStringFromEpoch'.

Within this function, locate this array:

`const aMonths = [`
    `'Jan',`
    `'Feb',`
    `'Mar',`
    `'Apr',`
    `'May',`
    `'Jun',`
    `'Jul',`
    `'Aug',`
    `'Sep',`
    `'Nov',`
    `'Dec',`
  `];`

Within the array, add **'Oct',** between **'Sep',** and **'Nov',**. Your new array will look like this:

`const aMonths = [`
    `'Jan',`
    `'Feb',`
    `'Mar',`
    `'Apr',`
    `'May',`
    `'Jun',`
    `'Jul',`
    `'Aug',`
    `'Sep',`
    `'Oct',`
    `'Nov',`
    `'Dec',`
  `];`

And now your Month string should calculate correctly.