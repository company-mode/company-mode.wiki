If your Emacs doesn't support SVG and/or you use it in a terminal a lot, the built-in alternative "icons" are pretty simple.

But you can setup a more featureful experience compared to the default text icons (#1083) with all-the-icons.

![Screenshot from 2021-04-14 09-17-44_s](https://user-images.githubusercontent.com/271877/114788396-0a5f5680-9d8a-11eb-8988-a75fe928a598.png)

```lisp
(require 'company)
(require 'all-the-icons)

(defface company-icon+ `((t (:inherit company-tooltip)))
  "Face for the margin icon in the `company-mode' tooltip."
  :group 'company-faces)

(defface company-current-icon+ `((t (:inherit company-tooltip-selection)))
  "Face for the margin icon for the current candidate in the `company-mode' tooltip."
  :group 'company-faces)

(defconst all-the-icons-lsp-kinds+
  (apply
   #'cons
   (cl-loop
    for parent-face in '(company-icon+ company-current-icon+)
    collect `((text        . ,(all-the-icons-material "text_fields"                 :face parent-face))
              (method      . ,(all-the-icons-material "functions" :face `(:inherit (all-the-icons-lyellow ,parent-face))))
              (function    . ,(all-the-icons-material "functions" :face `(:inherit (all-the-icons-lyellow ,parent-face))))
              (constructor . ,(all-the-icons-material "create"                    :face parent-face))
              (field       . ,(all-the-icons-material "adjust" :face `(:inherit (all-the-icons-lorange ,parent-face))))
              (variable    . ,(all-the-icons-material "adjust"                      :face parent-face))
              (class       . ,(all-the-icons-material "class" :face `(:inherit (all-the-icons-lred ,parent-face))))
              (interface   . ,(all-the-icons-material "settings_input_component"    :face parent-face))
              (module      . ,(all-the-icons-material "view_module"                 :face parent-face))
              (property    . ,(all-the-icons-material "settings"                    :face parent-face))
              (unit        . ,(all-the-icons-material "straighten"                  :face parent-face))
              (value       . ,(all-the-icons-material "filter_1"                    :face parent-face))
              (enum        . ,(all-the-icons-material "plus_one" :face `(:inherit (all-the-icons-lorange ,parent-face))))
              (keyword     . ,(all-the-icons-material "filter_center_focus"         :face parent-face))
              (snippet     . ,(all-the-icons-material "short_text"                  :face parent-face))
              (template    . ,(all-the-icons-material "short_text"                  :face parent-face))
              (color       . ,(all-the-icons-material "palette"                     :face parent-face))
              (file        . ,(all-the-icons-material "insert_drive_file"           :face parent-face))
              (folder      . ,(all-the-icons-material "folder"                      :face parent-face))
              (reference   . ,(all-the-icons-material "collections_bookmark"        :face parent-face))
              (struct      . ,(all-the-icons-material "streetview"                  :face parent-face)))))
  "Association between `eglot' LSP kinds and annotation icons for `company-mode'.
To reduce the amount of redundant processing in the margin function, this is defined
as a cons cell of icon alists, with the car alist being for regular candidates in the
company popup and the cdr alist for the current-candidate.

This structure means you don't have to do any processing, or propertising to pick an
icon for a candidate. A simple alist lookup is all you need... it might be worth
turning this into a hashset.")

(defconst all-the-icons-default-completion-icon+
  (cons (all-the-icons-faicon "leaf" :face 'company-icon+)
        (all-the-icons-faicon "leaf" :face 'company-current-icon+)))

(setq company-format-margin-function
      (defun company-format-margin-function+ (candidate selected)
        (concat
         (make-string company-tooltip-margin ? )
         (or
          (when-let ((kind (company-call-backend 'kind candidate)))
            (alist-get kind
                       (if selected
                           (cdr all-the-icons-lsp-kinds+)
                         (car all-the-icons-lsp-kinds+))))
          (if selected
              (cdr all-the-icons-default-completion-icon+)
            (car all-the-icons-default-completion-icon+))))))
```

## Nerd Icons
Terminal users will often end up certain fonts taking priority over other fonts and thus icons not matching their GUI counterparts. You can fix this using the [nerd-fonts](https://github.com/twlz0ne/nerd-fonts.el) package instead of all-the-icons and even merge the two together (see [all-the-icons#220](https://github.com/domtronn/all-the-icons.el/issues/220)).

![screenshot](https://user-images.githubusercontent.com/23294780/113089111-df4c0300-91de-11eb-8d22-241be72eb22b.png)

![screenshot](https://user-images.githubusercontent.com/23294780/112870159-d27fc000-90b5-11eb-9498-08114d154801.png)

```lisp

(defconst all-the-icons-lsp-kinds+
  (apply
   #'cons
   (cl-loop
    for parent-face in '(company-icon+ company-current-icon+)
    ;; TODO: Replace with whatever icons you want to use in place of these LSP kinds.
    collect `((text        . ,(all-the-icons-nerd-seti "text"                       :face parent-face))
              (method      . ,(propertize "ƒ"                                       'face `(:inherit (an-old-hope-yellow-int ,parent-face))))
              (function    . ,(all-the-icons-nerd-mdi "function"                    :face `(:inherit (an-old-hope-yellow-int ,parent-face))))
              (constructor . ,(all-the-icons-nerd-mdi "dna"                         :face parent-face))
              (field       . ,(all-the-icons-nerd-mdi "code-parentheses"            :face parent-face))
              (variable    . ,(all-the-icons-nerd-mdi "cube-outline"                :face parent-face))
              (class       . ,(all-the-icons-nerd-mdi "code-braces"                 :face `(:inherit (an-old-hope-red ,parent-face))))
              (interface   . ,(all-the-icons-nerd-mdi "arrow-down-bold-box-outline" :face parent-face))
              (module      . ,(all-the-icons-nerd-mdi "package-variant-closed"      :face parent-face))
              (property    . ,(all-the-icons-nerd-oct "code"                        :face parent-face))
              (unit        . ,(all-the-icons-nerd-mdi "code-brackets"               :face parent-face))
              (value       . ,(all-the-icons-nerd-mdi "numeric"                     :face parent-face))
              (enum        . ,(all-the-icons-nerd-fa  "sort-alpha-asc"              :face `(:inherit (an-old-hope-orange ,parent-face))))
              (keyword     . ,(all-the-icons-nerd-mdi "apple-keyboard-shift"        :face parent-face))
              (snippet     . ,(all-the-icons-nerd-mdi "subdirectory-arrow-left"     :face parent-face))
              (color       . ,(all-the-icons-nerd-mdi "palette"                     :face parent-face))
              (file        . ,(all-the-icons-nerd-mdi "file"                        :face parent-face))
              (reference   . ,(all-the-icons-nerd-mdi "format-list-bulleted"        :face parent-face)))))
  "Association between `eglot' LSP kinds and annotation icons for `company-mode'.
To reduce the amount of redundant processing in the margin function, this is defined
as a cons cell of icon alists, with the car alist being for regular candidates in the
company popup and the cdr alist for the current-candidate.

This structure means you don't have to do any processing, or propertising to pick an
icon for a candidate. A simple alist lookup is all you need... it might be worth
turning this into a hashset.")
```