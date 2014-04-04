This page is about writing backends 

### Simple example

This backend will propose `foobar foobaz foobarbaz` whenever you type `foo`.

``` scheme
(defun company-simple-backend (command &optional arg &rest ignored)
  (interactive (list 'interactive))
  (case command
    (interactive (company-begin-backend 'company-my-backend))
    (prefix (when (looking-back "foo\\>")
              (match-string 0)))
    (candidates (when (equal arg "foo")
                  (list "foobar" "foobaz" "foobarbaz")))
    (meta (format "This value is named %s" arg))))
```

### Advanced example

This backend will complete after `.` or `->`, using `company-advanced-keywords` to generate `meta` & `annotate` strings. To understand what `annotation` or `meta` does, read the docstring of the variable `company-backends`. 

Tips: 

* Using `company-grab-symbol-cons` simplifies writing the `prefix` part.
* Using `put-text-property` can be used to to differentiate between various overloads that should still complete to the same text, like inside `company-advanced--annotation`.

``` scheme
(defvar company-advanced-keywords
  '(("foo" "overload 1") ("foo" "overload 2") ("bar" "method 1")))

(defun company-advanced--make-candidate (candidate)
  (let ((text (copy-sequence (car candidate)))
        (meta (cadr candidate)))
    (propertize text 'meta meta)))

(defun company-advanced--candidates (prefix)
  (let (res)
    (dolist (item company-advanced-keywords)
      (when (string-prefix-p prefix (car item))
        (push (company-advanced--make-candidate item) res)))
    res))

(defun company-advanced--meta (candidate)
  (format "This will use %s of %s"
          (get-text-property 0 'meta candidate)
          (substring-no-properties candidate)))

(defun company-advanced--annotation (candidate)
  (format " (%s)" (get-text-property 0 'meta candidate)))

(defun company-advanced (command &optional arg &rest ignored)
  (interactive (list 'interactive))
  (case command
    (interactive (company-begin-backend 'company-advanced))
    (prefix (company-grab-symbol-cons "\\.\\|->" 2))
    (candidates (company-advanced--candidates arg))
    (annotation (company-advanced--annotation arg))
    (meta (company-advanced--meta arg))))
```