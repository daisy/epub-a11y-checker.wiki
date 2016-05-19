# Technical Requirements for an EPUB accessibility checker
 
## User interface / API
 
The a11y checker must be able to be used as:
 
 * a Command Line Interface tool
 * a Web application
 * a REST Application Programming Interface
 
## Input
 
The a11y checker can check:
 
 * a packaged EPUB publication
 * an expanded EPUB directory
 * single EPUB Content Documents
 
## Output
Issues reports
The checker must return a list of issues for each verified criterion failure.
 
Each issue:
 * must be either associated to a WCAG level or be labeled as EPUB-specific.
 * should include a description and reference to the failed WCAG criterion or EPUB-specific rule.
 * should contain a pointer to the corresponding location in the input, as precisely as possible
 * if possible, should contain a pointer to the techniques recommended to fix it.
 
The checker must also return a summary report indicating:
 * the eventual presence and count of warnings/errors
 * the identified accessibility properties
 
Issues can be of several natures:
 * strict failures
 * warnings
 * identification of something that requires further human-driven inspection
 
Accessibility Metadata recommendations
 * Provide recommendations for missing or incorrect accessibility metadata to the extent possible.
 
The output must be available in a documented machine-readable format (likely in JSON).
 
 
## Checks
 
 * seamlessly integrates all the EpubCheck checks
 * include automated WCAG tests (based on the work of the Auto WCAG CG)
 * extra EPUB-specific accessibility tests
 * check the presence of correct accessibility metadata
 * evaluate the structure of SMIL Media Overlays
 * check the rules related to page markers
 
### Configurability
 
The tool must be configurable to allow:
 * changing the severity level of each check (e.g. moving an A-level check to AA)
 * selecting the list of checks to be runned (resp. ignored)
 * setting the level of details (for instance "report only the first 3 occurences of failures to a given criterion")
 * Automated tests module to reject publications with poor accessibility, before moving to stage of human assisted testing
 
## Extensibility
 
The architecture must make it easy to implement new checks, for instance via API hooks or a module system
 
## Runtime environment
 
The accessibility checker must evaluate the DOM of Content Documents, as manipulated by a browser or RS environment.
 
Is possible, the accessibility checker should be adaptable to several browser engines or reading systems.
 
## Documentation
 
 * user documentation
 * detailed list of checks
 * developer documentation