The graphics should be transparent images.

# How to contribute Art #

Export each image as separate files, and zip those files with a JSON file that encodes the file as a DataURI, as seen below.

    {
        "name-of-file": DataURI("./path/to/file"),
        "name-of-file": DataURI("./path/to/file"),
        "name-of-file": DataURI("./path/to/file")
    }