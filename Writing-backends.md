# Writing backends

This page is about writing backends 

## Simple example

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

## Advanced example

This backend will complete after `.` or `->`, using `company-advanced-keywords` to generate `meta` & `annotate` strings. Note the trick of using `put-text-property` to differentiate between various overloads.

``` scheme
(defvar company-advanced-keywords '(("foo" "foo overload 1") ("foo" "foo overload 2") ("bar" "bar method 1")))

(defun company-advanced--make-candidate (candidate)
  (let* ((text (copy-sequence (car candidate)))
         (meta (copy-sequence (cdar candidate))))
    (put-text-property 0 1 'meta meta text)))

(defun company-advanced--candidates (prefix)
  (let* ((results (--filter (s-starts-with? prefix (car it)) company-advanced-keywords)))
    (-map 'company-advanced--make-candidate results)))

(defun company-advanced--meta (candidate)
  (get-text-property 0 'meta candidate))

(defun company-advanced--annotate (candidate)
  (format "%s full signature: %s" candidate (company-advanced--meta candidate)))

(defun company-advanced-backend (command &optional arg &rest ignored)
  (interactive (list 'interactive))
  (case command
    (interactive (company-begin-backend 'company-my-backend))
    (prefix (company-grab-symbol-cons "\\.\\|->" 2))
    (candidates (company-advanced--candidates arg))
    (annotate (company-advanced--annotate arg))
    (meta (company-advanced--meta arg))))
```