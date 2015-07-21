# FAQ

## How can I build with my own local git?

It's little bit troublesome. The only way to work with your own local modifications is to set your own rc file.
However, here's tricky method for you!

    $ mkdir -p ~/.config
    $ cat gstreamer.jhbuild >> jhbuildrc 

Now, you have your local rc file, then modify it to make jhbuild recognize your local git location.

    $ vi ~/.config/jhbuildrc

Or, 

    $ emacs ~/.config/jhbuildrc

Add your repository information there

    repos['gstreamer'] = 'file:///path/for/gstreamer/'    

Edit base path

    _basepath = os.path.dirname('/pah/for/your/jhbuild-gstreamer/.')

Run jhbuild with jhbuild, not jg

    $ jhbuild -f ~/.config/jhbuildrc build [module]

*Note* The repository path should indicate a parent directory for all of gstreamer modules.


One more thing!
Jhbuild will clone or update from your path, so you shouldn't forget to commit before trying to compile.


## My jhbuild seems not to recognize repository.

If you see error message, your jhbuild is outdated.

> jhbuild build: unknown repository type system

Please, use a proper version of jhbuild, or refer to README.
