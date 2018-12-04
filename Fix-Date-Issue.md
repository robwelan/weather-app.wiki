This basic error slipped through the cracks.

Inside engine/tools.js, find 'getDateStringFromEpoch'.

Within this function, locate this line:

const sMonth = aMonths[date.getUTCMonth()];

and change it to this:

const sMonth = aMonths[date.getUTCMonth() - 1];

And now your Month string should calculate correctly.