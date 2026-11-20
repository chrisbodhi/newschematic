+++
draft = false
categories = ["emacs",]
tags = []
comments = false
showcomments = false
showpagemeta = true
title = "M-AI-lleable software: Claude in Emacs as ghost in the shell"
date = 2026-10-31
+++

Perhaps there is nowhere else in Computation where the idea of malleable software is best experienced as with Emacs. Leaving aside that the "E" in Emacs stands for "Extensible"[^1], the true beating heart of the ~IDE~ ~operation system~ text manipulation system is its loop: pop the hood while the engine's running, tune something, and get immediate feedback on your change. But, just like in comfortably fiddling with the throttle tension cable on your Chevy small-block requires a barrier to entry in the way of background knowledge (and probably some light burns), so does Emacs. For those of us with many, many other ~dumb ideas to vibecode~ tasks at hand, the time it takes to overcome that barrier to entry can dissuade us from unlocking a meaningful connection to our machine. We also hinder ourselves from getting closer to experiencing the PC Revolution that never happened.

But, what if we could tell the machine how we wanted it to behave, and it would do that? Certainly, this wouldn't be that revolution, not the capital-R Revolution, but perhaps a starting skirmish or an especially heart-wrenching pamphlet circulated among the people. And starting from a fresh install of Emacs, it's only about 100 lines of code to get started (not much of a pamphlet, but still).

## A note on format

Out of the box, Emacs has the ability to execute code embedded in document files. Think of the inverse of your typical file of code, where the comments are in the minority, and are ignored 

In most code, measured line by line, comments are in the minority. They're ignored by every computer system -- linter, type-checker, compiler, &c (general statements are general). This is how programming is done. The idea of _literate_ programming, however, inverts[^2] this ratio: much more attention is paid to the prose providing background, explanations, reflections on the hum of the computer's fan, &c. Since reading (often grayed-out) comments would strain the eyes, Emacs' org-mode[^3] provides support for literate programming out of the box: write as you would in a regular word processing document, and then wrap the code snippets with a special syntax, like how

```
```ts
```

lets the Markdown processor know that you would like the lines that follow to be rendered in a monospace font with TypeScript syntax highlighting. On the backend, org-mode pulls out the code blocks embedded through the document into a single file, and executes it. This way, you can share values between blocks without having to cram everything into one big block of code.

## What's in this minimal config

The start of this malleable config is simply in making it malleable via natural language.

### The two loops

1. **Edit config.** Claude edits `config.org` on disk. `global-auto-revert-mode` reverts the buffer, `after-revert-hook` fires, and only the changed blocks are evaluated.
2. **Try something.** Claude calls `cb_eval_elisp` for a one-off experiment. When it works, Claude writes it into `config.org`, which makes loop 1 the durable path.

| Section | Role in "change it, see it now" |
|---|---|
| **Live config → Hot reload** (l.1198) | **Core.** Saving or reverting `config.org` evaluates only the `emacs-lisp` blocks whose body hash changed. |
| **Live config → Claude drives the running Emacs** (l.1077) | **Core.** MCP tools `cb_eval_elisp`, `cb_describe_symbol` and `cb_apropos` let Claude evaluate in the live session. |
| **claude-code-ide** (l.1019) | **Core.** The chat surface and the MCP bridge. |
| `init.el` plus literate tangling | **Core.** `org-babel-load-file` retangles automatically when `config.org` is newer than `config.el`. |


## Minimal config

### init.el

`init.el` is the only hand-written elisp file. Everything else is generated from `config.org`.

```elisp
;;; init.el --- in the beginning  -*- lexical-binding: t; -*-

(setq custom-file (expand-file-name "custom.el" user-emacs-directory))
(load custom-file 'noerror)

(org-babel-load-file (expand-file-name "config.org" user-emacs-directory))

;;; init.el ends here
```

- **`custom-file`:** it points at `custom.el` so `M-x customize` writes there, not into `init.el`, and `config.org` stays the one place that holds configuration.
- **`org-babel-load-file`:** it tangles `config.org` to `config.el` and loads it. It retangles only when `config.org` is newer than `config.el`, so edits made while Emacs is closed are picked up on the next start.
- **Hot reload:** the hot-reload block below evaluates changed blocks in the running session. It doesn't retangle, so `config.el` catches up at the next startup.

### Prerequisites

- **Emacs 31.** `use-package`, `:vc` (`package-vc`) and Org are all built in, so nothing needs installing by hand.
- **Git.** `:vc` clones `claude-code-ide` straight from GitHub.
- **Network access to GitHub and GNU ELPA** on first run. Installing `claude-code-ide` pulls its dependencies from GNU ELPA.
- **The `claude` CLI** (Claude Code), installed and on `PATH`. `claude-code-ide` runs it in a terminal buffer.

Hot reload needs none of this except Emacs.

### config.org

`config.org` is three blocks, in this order: live config, hot reload, and Claude in Emacs. The order matters.

## Live config

### Lexical binding

The generated `config.el` has no header of its own, so this block supplies the cookie. It must stay the first block.

```elisp
#+begin_src emacs-lisp
;;; config.el --- generated from config.org -- DO NOT EDIT BY HAND  -*- lexical-binding: t; -*-
#+end_src
```

### Hot reload

This comes before anything that needs the network. If package install fails, the load aborts at that point, and hot reload is already running.

```elisp
#+begin_src emacs-lisp
(require 'cl-lib)
(require 'ob-core)
(global-auto-revert-mode 1)

(defvar cb/live-file (expand-file-name "config.org" user-emacs-directory))
(defvar cb/live-seen nil "Hashes of config.org blocks already evaluated.")

(defun cb/live-blocks ()
  "Return (HASH . BODY) for each plain elisp block in this org buffer."
  (let (blocks)
    (org-with-wide-buffer
     (org-babel-map-src-blocks nil
       (when (and (member lang '("emacs-lisp" "elisp"))
                  (not (string-match-p ":tangle" header-args)))
         (push (cons (secure-hash 'sha1 body) body) blocks))))
    (nreverse blocks)))

(defun cb/live-eval (body)
  "Eval each form in BODY, one at a time; return the number of errors."
  (let ((pos 0) (errors 0))
    (condition-case err
        (while t
          (let* ((read (read-from-string body pos))
                 (form (car read)))
            (setq pos (cdr read))
            (condition-case err
                (if (and (memq (car-safe form) '(defvar defcustom))
                         (cddr form) (default-boundp (cadr form)))
                    (set-default (cadr form) (eval (nth 2 form) t))
                  (eval form t))
              (error (cl-incf errors)
                     (message "live: %s in %S" (error-message-string err)
                              (take 2 form))))))
      (end-of-file nil)
      (error (cl-incf errors) (message "live: %s" (error-message-string err))))
    errors))

(defun cb/live-apply ()
  "Eval the blocks of this buffer that changed since the last apply."
  (let* ((blocks (cb/live-blocks))
         (changed (cl-remove-if (lambda (b) (member (car b) cb/live-seen)) blocks))
         (errors 0))
    (when cb/live-seen
      (dolist (b changed) (cl-incf errors (cb/live-eval (cdr b))))
      (when changed
        (message "live: %d block(s), %d error(s)" (length changed) errors)))
    (setq cb/live-seen (mapcar #'car blocks))))

(define-minor-mode cb/live-mode
  "Eval changed `emacs-lisp' blocks whenever this buffer is saved or reverted."
  :lighter " Live"
  (dolist (hook '(after-save-hook after-revert-hook))
    (if cb/live-mode
        (add-hook hook #'cb/live-apply nil t)
      (remove-hook hook #'cb/live-apply t))))

(add-hook 'find-file-hook
          (lambda ()
            (when (and buffer-file-name (file-equal-p buffer-file-name cb/live-file))
              (cb/live-mode 1))))

;; What's running is what's on disk right now.
(unless cb/live-seen
  (with-temp-buffer
    (insert-file-contents cb/live-file)
    (delay-mode-hooks (org-mode))
    (setq cb/live-seen (mapcar #'car (cb/live-blocks)))))
#+end_src
```

### Claude in Emacs

This needs the network on first run: it clones `claude-code-ide` and installs its dependencies.

```elisp
#+begin_src emacs-lisp
(use-package claude-code-ide
  :vc (:url "https://github.com/manzaltu/claude-code-ide.el")
  :bind ("C-c a a" . claude-code-ide)
  :config (claude-code-ide-emacs-tools-setup))

(with-eval-after-load 'claude-code-ide-emacs-tools
  (setq claude-code-ide-mcp-server-tools
        (cl-remove-if (lambda (s) (equal (plist-get s :name) "cb_eval_elisp"))
                      claude-code-ide-mcp-server-tools))
  (claude-code-ide-make-tool
   :function (lambda (expression)
               (prin1-to-string
                (eval (car (read-from-string (concat "(progn " expression ")"))) t)))
   :name "cb_eval_elisp"
   :description "Evaluate Emacs Lisp in the user's running Emacs and return the last value. Changes take effect immediately."
   :args '((:name "expression" :type string
            :description "One or more Emacs Lisp forms"))))
#+end_src
```

## The next step

A responsive editor that adapts to the user and the job to be done. That makes available contextually-relevant information, but passively and quietly. That brings context not quite to the forefront, but within reach as soon as it's needed.

[^1]: Who amongst us hasn't been burned by promises of extensible Anything more times than they'd care to count?
[^2]: As I tell my kids when I flip them upside down, "Invert! Always invert!" This is what Jacobi certainly meant.
[^3]: Emacs has lots of modes for lots of different types of tasks: one for every programming language, of course, but also email, prose, &c.
