+ usage

| | |
|:---|:---:|
| * | headline |
| M-RET (org-meta-return) |
| C-o (open-line) | blank line |
| ** |  2nd header | 
| M-RET M-right |
| Move a subtree up	 | M-up	C-c C-x u |
| Move a subtree down	 | M-down	C-c C-x d |
| Demote a subtree	 | S-M-right	C-c C-x r |
| Promote a subtree	 | S-M-left	C-c C-x l |
| Demote a headline	 | M-right	C-c C-x <right> |
| Promote a headline	 | M-left	C-c C-x <left> |
| Collapse or expand a subtree	TAB	 
| Collapse or expand everything    S-TAB
| Move a subtree up	 | M-up	C-c C-x u |
| Move a subtree down		    | M-down	C-c C-x d |
| Demote a subtree		    | S-M-right	C-c C-x r |
| Promote a subtree		    | S-M-left	C-c C-x l |
| Demote a headline		            | M-right	C-c C-x <right> |
| Promote a headline		            | M-left	C-c C-x <left> |
| Collapse or expand a subtree |	TAB |	 
| Collapse or expand everything |	S-TAB |


~ design


create dir ~/org ..

//headlines
* headline
 M-RET (org-meta-return)
C-o (open-line) ; blank line
** 2nd header 
M-RET M-right

//shortcuts
Move a subtree up	org-metaup / org-move-subtree-up	M-up	C-c C-x u
Move a subtree down	org-metadown / org-move-subtree-down	M-down	C-c C-x d
Demote a subtree	org-shiftmetaright / org-demote-subtree	S-M-right	C-c C-x r
Promote a subtree	org-shiftmetaleft / org-promote-subtree	S-M-left	C-c C-x l
Demote a headline	org-metaright / org-do-demote	M-right	C-c C-x <right>
Promote a headline	org-metaleft / org-do-promote	M-left	C-c C-x <left>
Collapse or expand a subtree	org-cycle (while on headline)	TAB	 
Collapse or expand everything	org-shifttab (org-cycle)	S-TAB


//enable
auto-enable
(require 'org)
(add-to-list 'auto-mode-alist '("\\.org$" . org-mode))
manual  M-x org-mode  
per-file basis, add to line1
    -*- mode: org -*- 
- ~/org
shift

// -- use-case - search
C-x 2|3 ; vert|hor split
C-x o   ; switch other win
C-x 1   ; delete other win
C-s|r   ;   search fwd|bkwd
C-c r   ;   regex search
    all entries cat ;   cat
    cat not catch   ;   \<cat\>
    2006 2007 2008  ;   200[678]

// links
anchor <<todo>>
link [[todo]] (top of file)
-- link to search, [[ kw kw2 ]]
C-c C-o (org-open at-point) ; open the link
click on the link   ; opens it
..if anchor is def then will only link to that

- jargon links
*** glossary
<<<radio target>>> A word or phrase that is automatically hyperlinked whenever it appears. 
<<<regexp>>> A regular expression. See the Emacs info manual. 
..enable radio targets
 C-c C-c (org-ctrl-c-ctrl-c)

//publish
C-c C-e (org-export) 
    `h` (org-export-as-html)   ; export html
     `l` (org-export-as-latex) 
- latex -> pdf 
or
export it as HTML, open it in OpenOffice.org Writer, and use the Export to PDF feature
- default pub all content
to limit to visible
C-c C-e v (org-export-visible) + h|l (html\latex)

=> export to html on each save
    (defun wicked/org-publish-files-maybe ()
      "Publish this file."
      (org-export-as-html-batch)
      nil)
    (add-hook 'org-mode-hook  ;; (1)
     (lambda () 
      (add-hook (make-local-variable 'after-save-hook) ;; (2)
                'wicked/org-publish-files-maybe)))
    ---
    (1) Every time a buffer is set to Org mode…
    (2) Add a function that publishes the file every time that file is saved.

=> publish only if flag  "#+PUBLISH" added to a line
    (defun wicked/org-publish-files-maybe ()
          "Publish this file if it contains the #+PUBLISH: keyword"
          (save-excursion
           (save-restriction
            (widen)
            (goto-char (point-min))
            (when (re-search-forward 
                   "^#?[ \t]*\\+\\(PUBLISH\\)"
                   nil t) 
             (org-export-as-html-batch)   
             nil))))

    (add-hook 'org-mode-hook
     (lambda ()
      (add-hook (make-local-variable 'after-save-hook)
                'wicked/org-publish-files-maybe)))


//integrate with Remember, collect notes
~/.emacs
    (global-set-key (kbd "C-c r") 'remember)    ;; (1)
    (add-hook 'remember-mode-hook 'org-remember-apply-template) ;; (2)
    (setq org-remember-templates  
          '((?n "* %U %?\n\n  %i\n  %a" "~/notes.org")))  ;; (3)
    (setq remember-annotation-functions '(org-remember-annotation)) ;; (4)
    (setq remember-handler-functions '(org-remember-handler)) ;; (5)
    ---
    1: Handy keyboard shortcut for (r)emember
    2: Creates a template for (n)otes
    3: Create a note template which saves the note to ~/notes.org, or whichever Org file you want to use
    4: Creates org-compatible context links
    5: Saves remembered notes to an Org file


C-c r n (remember, Notes template)  ;   pop-up buffer with link to prev
write note
C-c C-c (remember-buffer)   ; save close buffer

==> store snippets, capture ideas as come-up


//checklist progress
C-c # (org-update-checkbox-count)   ;   update the count curr head
C-u C-c C-# (org-update-checkbox-count) ;   update all checkbox counts


