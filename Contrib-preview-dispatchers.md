## Preview `azw3` and `mobi` files with thumbnail

```elisp
(dirvish-define-preview azw3 (file ext preview-window)
  "Preview azw3 files.
Require: `ebook-meta' (executable)"
  :require ("ebook-meta")
  (when (member ext '("azw3" "mobi"))
    (let* ((width (dirvish-media--img-size preview-window))
           (height (dirvish-media--img-size preview-window 'height))
           (cache (dirvish--img-thumb-name file width ".jpg")))
      (if (file-exists-p cache)
          `(img . ,(create-image cache nil nil :max-width width :max-height height))
        `(cache . ("ebook-meta" "--get-cover" ,cache ,file))))))

(push 'azw3 dirvish-preview-dispatchers)
```

Credit: @tianzhushan from emacs-china.org