This page contains the roadmap for the project

### v 0.2
- Create a separate crate for document conversion functionality (pandoc-like cli)
- Hide notebook extra outputs (or change to suitable format)
- `init` command gets template from repository.
- The base template should be improved (details will be in the corresponding repo but includes proper responsive support)
- Improve documentation
    - Explain the project metadata object
    - Explain the basics of templating
    - Improve base template file structure and add comments for easier customization.

### v 0.3
- Refactor project configuration API.
    - Simple configuration with arbitrary levels.
    - A complete iterator based flow for document processing.
        One possibility is to use an Rc/Arc approach where content iterators simply reference the configuration.

### v ??
- A python spec for loaders, processors, and generators. 
- Arbitrary format specifications (allow extending cdoc through its API)
    - Consider allowing extensions through configuration alone

### v 1.0
- Interactive code execution
- Support arbitrary output format extensions
- Template support for notebook outputs