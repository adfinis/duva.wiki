We hereby agree on a number of simplifications with regard to implementation in order to avoid unnecessary implementation costs.

## Form Elements 

### The following form elements are defined as MUST:
* Text field (text box)

* Dropdown

* Checkbox

* Radio button

* Date picker (date/time)

* Matrix/table field (structured, possibly tabular input)

* File upload (file upload with drag & drop, validation)

### Caluma is providing this form elements we need to consider to fullfill requirements: 
* DynamicChoiceQuestion / DynamicMultipleChoiceQuestion
  → Dynamic drop-down options from external APIs

* FormQuestion (Subforms)
  → Nested forms within a form

* StaticQuestion
  → Pure information display without input

* CalculatedFloatQuestion
  → Automatically calculated fields (only planned in SOLL as "Field Calculations")

* IntegerQuestion / FloatQuestion
  → Special number inputs (distinct from generic text fields)

### Mapping 

DUVA Form Field | Caluma Question Type | Comments
-- | -- | --
Text Field (Text) | TextQuestion | Single-line text entry
Dropdown | ChoiceQuestion | Single selection from a list
Checkbox | MultipleChoiceQuestion | Multiple selection (for multiple checkboxes), or ChoiceQuestion (for single checkbox as Yes/No)
Radio button | ChoiceQuestion | Single selection with multiple options
Date picker (date/time) | DateQuestion | Date selection
Matrix/table fields | TableQuestion | Table structure for structured data entry
File upload | FileQuestion | File upload with drag & drop
Textarea (multiline) | TextareaQuestion | Extension
Number field (integer) | IntegerQuestion | Extension
Number field (float) | FloatQuestion | Extension
Calculated fields | CalculatedFloatQuestion | PLANNED (Field Calculations)
Dynamic drop-downs | DynamicChoiceQuestion/DynamicMultipleChoiceQuestion | CAN (External Data Sources)
Nested forms | FormQuestion | Future
Static display/info | StaticQuestion | Future

