## vim

Add the following to your `ftdetect/ruby.vim` script:

    " CocoaPods
    au BufNewFile,BufRead Podfile,*.podspec      set filetype=ruby