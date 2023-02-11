Welcome to the covid-indoor wiki!

It would be nice to develop a fully fleshed out documentation of how the model and app work, but until then I will use this as a space to jot down some helpful notes when debugging.

If the page reloads/refreshes without any error messages when switching between URL queries (i.e., changing units or language), directly visiting the page via the erroneous URL query directly typed into the search bar (say, http://127.0.0.1:8050/?lang=cs) using the app debug mode (debug=True) will give a more helpful console log that will usually point towards the error.
