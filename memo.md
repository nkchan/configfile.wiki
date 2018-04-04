## コピペ
user-configに

```
  (defun copy-to-clipboard ()
    "Copies selection to x-clipboard."
    (interactive)
    (if (display-graphic-p)
        (progn
          (message "Yanked region to x-clipboard!")
          (call-interactively 'clipboard-kill-ring-save)
          )
      (if (region-active-p)
          (progn
            (shell-command-on-region (region-beginning) (region-end) "xsel --clipboard --input")
            (message "Yanked region to clipboard!")
            (deactivate-mark))
        (message "No region active; can't yank to clipboard!")))
    )
  (defun paste-from-clipboard ()
    "Pastes from x-clipboard."
    (interactive)
    (if (display-graphic-p)
        (progn
          (clipboard-yank)
          (message "graphics active")
          )
      (insert (shell-command-to-string "xsel --clipboard --output"))
      )
    )
  (evil-leader/set-key "o y" 'copy-to-clipboard)
  (evil-leader/set-key "o p" 'paste-from-clipboard)
```

を設定


```     
     javascript
     html
     python
     markdown
     ruby
     helm
     auto-completion
     emacs-lisp
     git
     pdf-tools
     spell-checking
     syntax-checking
     version-control
     yaml
````

```
   dotspacemacs-default-font '("RictyDiminished"
                               :size 20
                               :weight normal
                               :width normal
                               :powerline-scale 1.1)

```

## 日本語設定

```
apt install emacs-mozc-bin
```

```
   dotspacemacs-additional-packages
   '(
     mozc
     mozc-im
     mozc-popup
     )
```

```
(defun dotspacemacs/user-config ()
  "Configuration function for user code..."

  ;; mozc
  (when (require 'mozc nil t)
    (setq default-input-method "japanese-mozc")
    (global-set-key (kbd "s-j") 'toggle-input-method) ;; [⌘ + j]
    (defvar mozc-candidate-style) ;; avoid compile error
    (if (require 'mozc-popup nil t)
        (setq mozc-candidate-style 'popup)
      (setq mozc-candidate-style 'echo-area)))

  )

```