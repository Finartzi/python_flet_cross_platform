# Python and Flet Cross Plattform Application
Flet + Python: Cross-Platform App (Desktop | Mobile | Web) 

- https://www.youtube.com/watch?v=jqAQ4oQGUH0
- https://github.com/Joshwen7947
- https://github.com/Finartzi/python_flet_cross_platform#
- https://python.land/virtual-environments/virtualenv 
- https://flet.dev/docs/cookbook/packaging-desktop-app/

## Documentation
- https://flet.dev/docs/

# Install/ activate virtual environment

    $ source .venv/bin/activate
    $ pip install 'flet[all]'

## Issue solve:
- https://stackoverflow.com/questions/78007193/error-while-loading-shared-libraries-libmpv-so-1-cannot-open-shared-object-fil
### Source - https://stackoverflow.com/a/78479276
#### Posted by Humoyun Ahmedov, modified by community. See post 'Timeline' for change history
#### Retrieved 2025-12-11, License - CC BY-SA 4.0

    # locate libmpv.so
        /usr/lib/x86_64-linux-gnu/libmpv.so.2
        /usr/lib/x86_64-linux-gnu/libmpv.so.2.2.0
    # sudo ln -s /usr/lib/x86_64-linux-gnu/libmpv.so.2 /usr/lib/x86_64-linux-gnu/libmpv.so.1

## Packaging the App

https://flet.dev/docs/cookbook/packaging-desktop-app/

    pip install pyinstaller
    # flet pack your_program.py
    flet pack app.py

    # Change the name of the bundle:
    # flet pack your_program.py --name bundle_name
    flet pack app.py --name temperature_value_converter

    # Change the icon of the bundle:
    pip install pillow              # changes icon to plattform specific format
    # flet pack your_program.py --icon <your-image.png>
    flet pack app.py --icon icon.png

#### Output
    dist/your_program               # on linux
    open dist/your_program.app      # on MacOS
    dist\your_program.exe           # on Windows
    Zip the output folder contents - ready.


