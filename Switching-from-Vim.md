# Complete using <kbd>TAB</kbd> only
Vim has a convenient auto-complete behaviour where a single key is used to both select a completion candidate from the list and to insert it in the buffer. Vim's plugins such as YouCompleteMe and neocomplete use <kbd>TAB</kbd> key for that. Pressing <kbd>TAB</kbd> selects the first item in the completion menu and inserts it in the buffer. Pressing <kbd>TAB</kbd> again selects the second item and replaces the inserted item with the second one. This can continue as long as you wish to cycle through the menu. There's no need to press <kbd>↵ RET</kbd> to finish the completion, you can just continue typing. For those who are used to this, selecting the completion with <kbd>↵ RET</kbd> feels like a waste of time :)

Company has a frontend called `company-tng` that emulates this behaviour. You can get started by adding this line to your Company configuration:

    (company-tng-configure-default)

For more details, please see the documentation at [company-tng.el](https://github.com/company-mode/company-mode/blob/master/company-tng.el).

![Example](https://cloud.githubusercontent.com/assets/3653680/15452231/facfc30e-1fac-11e6-961e-9c99ec4d7497.gif)