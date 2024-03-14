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
 (define-key company-active-map (kbd "<tab>") #'company-complete-common-or-cycle)
 (define-key company-active-map (kbd "S-TAB") (lambda () (interactive) (company-complete-common-or-cycle -1)))
 (define-key company-active-map (kbd "<backtab>") (lambda () (interactive) (company-complete-common-or-cycle -1))))
```

First <kbd>TAB</kbd> keypress will complete the common part of all completions, and the next will switch to the next completion in a cyclic fashion, meaning that if you reach the end you continue from the top. <kbd>S-TAB</kbd> will go in reverse direction.

# Documentation for completion candidates
`Company` default key bindings `f1` and `C-h` mapped to showing **a buffer** with the current candidate's documentation (when available).

The package [`company-quickhelp`](https://github.com/company-mode/company-quickhelp) is great if you want to see the documentation **in a pop-up**.

# Configure different backends for different modes
Example:
```el
(defun my-text-mode-hook ()
  (setq-local company-backends '(company-ispell)))

(add-hook 'text-mode-hook #'my-text-mode-hook)
```
For more information on backends configuration and usage, read `C-h v company-backends` documentation.

# Enable bindings conditionally: for a shown tooltip

The following example is convenient to use [in conjunction with a delayed tooltip](https://github.com/company-mode/company-mode/discussions/1214):

`company-pseudo-tooltip-unless-just-one-frontend-with-delay`.

```el
(defun my-company-keymap--filter-by-tooltip (command)
  "Return a COMMAND if a tooltip is shown; otherwise return nil."
  (when (and (boundp 'company-pseudo-tooltip-overlay)
             (overlayp company-pseudo-tooltip-overlay))
    command))

(define-key company-active-map (kbd "C-n")
            '(menu-item ""
                        company-select-next-or-abort
                        :filter my-company-keymap--filter-by-tooltip))

(define-key company-active-map (kbd "C-p")
            '(menu-item ""
                        company-select-previous-or-abort
                        :filter my-company-keymap--filter-by-tooltip))
```