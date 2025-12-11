# Python and Flet Cross Plattform Application
Flet + Python: Cross-Platform App (Desktop | Mobile | Web) 

- https://www.youtube.com/watch?v=jqAQ4oQGUH0
- https://github.com/Joshwen7947
- https://github.com/Finartzi/python_flet_cross_platform#
- https://python.land/virtual-environments/virtualenv 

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
