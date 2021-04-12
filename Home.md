`vilpy` is documented in the README.

The purpose of the wiki is to list configurations and tips that do not belong to the main documentation.

# Customization

## `paredit-forward-up`
The equivalent `vilpy` command for `paredit-forward-up` is `lispy-right`.
It is not bound to any key in the special mode map because it's equivalent to `ho` (`lispy-left` and`lispy-other`).

That said, you can bind to it some key of your preference:

``` emacs-lisp
(lispy-define-key lispy-mode-map "m" 'lispy-right)
```