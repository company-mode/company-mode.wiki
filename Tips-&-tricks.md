# Remap company's select next/previous candidate
The upcoming version of `company-mode` will be using <kbd>C-n</kbd> and <kbd>C-p</kbd> to switch between completions. If you are using the last release, you can do it in your local configuration as well:

```el
(with-eval-after-load 'company
  (define-key company-active-map (kbd "M-n") nil)
  (define-key company-active-map (kbd "M-p") nil)
  (define-key company-active-map (kbd "C-n") #'company-select-next)
  (define-key company-active-map (kbd "C-p") #'company-select-previous))
```

# Complete common or cycle on Tab and Backtab

The <kbd>TAB</kbd> key often does either of these functions. And here's how to make it do both:

```el
(with-eval-after-load 'company
 (define-key company-active-map (kbd "TAB") #'company-complete-common-or-cycle)
 (define-key company-active-map (kbd "<backtab>") (lambda () (interactive) (company-complete-common-or-cycle -1))))
```

First <kbd>TAB</kbd> keypress will complete the common part of all completions, and the next will switch to the next completion in a cyclic fashion, meaning that if you reach the end you continue from the top. <kbd>S-TAB</kbd> will go in reverse direction.

# Documentation pop-up for company
The package `company-quickhelp` is great if you want to see documentation for a function pop-up on the fly.  
https://github.com/expez/company-quickhelp

# Configure different backends for different modes
Example:
```el
(add-hook 'text-mode-hook
          (lambda ()
            (set (make-local-variable 'company-backends)
                 '(company-ispell))))
```
For more information on backends configuration and usage, read `C-h v company-backends` documentation.

