# Welcome to the SSS official Documentation!

## Overview

SSS is a _set-based_ language, this means that the main data are sets, this leads to mind bending ways to solve problems, to put it plain, big fucking headache.

The syntax is similar to Python or Nim. No `var` or `let` keyword, reassign and declaration look the same. Nextlines are significant, so are tabs(I only actually parse 4 spaces, actual tab character would probably break it)

The only way to loop or branch is with the `enum` keyword, since `enum` doesn't execute it's block if the set it's looping over is empty.