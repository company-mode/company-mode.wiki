# Remap company's select next/previous candidate
Remapping company's select function from `M-n` and `M-p` to e.g. `C-n` and `C-p`
can be done in two ways.
The first option is
```
(with-eval-after-load 'company
  (define-key company-active-map (kbd "M-n") nil)
  (define-key company-active-map (kbd "M-p") nil)
  (define-key company-active-map (kbd "C-n") #'company-select-next)
  (define-key company-active-map (kbd "C-p") #'company-select-previous))
```
and a second option is
```
  (with-eval-after-load 'company
  (define-key company-active-map (kbd "C-n") (lambda () (interactive) (company-complete-common-or-cycle 1)))
  (define-key company-active-map (kbd "C-p") (lambda () (interactive) (company-complete-common-or-cycle -1))))
```

In the first option we go through the completion list as we normally would.
In the second option we common part of the completion gets completed and the cycling goes in a cyclic fashion,
meaning that if you reach the end you continue from the top.

# Documentation pop-up for company
The package `company-quickhelp` is great if you want to see documentation for a function pop-up on the fly.  
https://github.com/expez/company-quickhelp
