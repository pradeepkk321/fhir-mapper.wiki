# Excel Mapping Builder - User Guide

**Create FHIR mappings in Excel instead of writing JSON!**

---

## Overview

The Excel Mapping Builder allows you to create, edit, and manage FHIR mapping configurations using familiar spreadsheet software instead of editing JSON files. This makes it easier for non-developers to create mappings.

### Key Benefits

✅ **No JSON knowledge required** - Work in Excel  
✅ **Visual editing** - See all fields at once  
✅ **Dropdown validation** - Prevent common mistakes  
✅ **Built-in reference** - Examples and documentation included  
✅ **Bidirectional** - Convert Excel ↔ JSON seamlessly  
✅ **Batch processing** - Convert entire directories  

---

## Quick Start

### 1. Generate a Template

```bash
# Create blank template
java -jar fhir-mapper-cli.jar template my-mapping.xlsx

# Or use interactive mode
java -jar fhir-mapper-cli.jar interactive
```

### 2. Edit in Excel

Open `my-mapping.xlsx` in Excel or Google Sheets:

**Sheet 1: Mapping Info**
| Property | Value |
|----------|-------|
| id | patient-json-to-fhir-v1 |
| name | Patient JSON to FHIR Mapping |
| version | 1.0.0 |
| direction | JSON_TO_FHIR |
| sourceType | PatientDTO |
| targetType | Patient |

**Sheet 2: Field Mappings**
| id | sourcePath | targetPath | dataType | required |
|----|------------|------------|----------|----------|
| patient-id | patientId | identifier[0].value | string | TRUE |
| patient-name | firstName | name[0].given[0] | string | TRUE |
| patient-gender | gender | gender | code | TRUE |

### 3. Convert to JSON

```bash
# Single file
java -jar fhir-mapper-cli.jar convert --excel-to-json my-mapping.xlsx my-mapping.json

# Entire directory
java -jar fhir-mapper-cli.jar batch --excel-to-json ./excel-mappings ./mappings/resources
```

### 4. Use in Your Application

```java
MappingLoader loader = new MappingLoader("./mappings");
MappingRegistry registry = loader.loadAll();

ResourceMapping mapping = registry.findByName("Patient JSON to FHIR Mapping");
// Or: registry.findById("patient-json-to-fhir-v1");

Patient patient = engine.jsonToFhirResource(dto, mapping, context, Patient.class);
```

---

## Excel File Structure

### Sheet 1: Mapping Info

Define the overall mapping metadata.

| Field | Required | Description | Example |
|-------|----------|-------------|---------|
| **id** | Yes | Unique identifier (alphanumeric, hyphens, underscores) | patient-json-to-fhir-v1 |
| **name** | Recommended | Human-readable name | Patient JSON to FHIR Mapping |
| **version** | No | Version number | 1.0.0 |
| **direction** | Yes | JSON_TO_FHIR or FHIR_TO_JSON | JSON_TO_FHIR |
| **sourceType** | Yes | Source type name | PatientDTO |
| **targetType** | Yes | Target FHIR resource or DTO | Patient |

**Important Notes:**
- `id` must be unique across all mappings in your registry
- `name` should also be unique for easy lookup with `registry.findByName()`
- `direction` has dropdown validation in the template

---

### Sheet 2: Field Mappings

Define individual field transformations.

| Column | Required | Description | Example |
|--------|----------|-------------|---------|
| **id** | Yes | Unique field identifier | patient-identifier |
| **sourcePath** | Conditional* | Path in source object | patientId |
| **targetPath** | Yes | Path in target object | identifier[0].value |
| **dataType** | No | FHIR data type | string |
| **transformExpression** | No | JEXL expression | fn.replace(value, '-', '') |
| **condition** | No | When to apply mapping | ssn != null |
| **validator** | No | Validation rule | notEmpty() |
| **required** | No | TRUE or FALSE | TRUE |
| **defaultValue** | No | Default/constant value | $ctx.settings['system'] |
| **lookupTable** | No | Lookup table ID | gender-lookup |
| **description** | No | Documentation | Patient MRN identifier |

*Required unless `defaultValue` is provided

---

### Sheet 3: Reference

Built-in documentation with:
- Valid data types
- Transform functions
- Context variables
- Examples

---

### Sheet 4: Examples

Real-world mapping examples showing:
- Simple field mapping
- Transform expressions
- Conditional mapping
- Default values from context
- Lookup tables

---

## Field Mapping Patterns

### 1. Simple Field Mapping

Copy field as-is:

| id | sourcePath | targetPath | dataType | required |
|----|------------|------------|----------|----------|
| patient-name | firstName | name[0].given[0] | string | TRUE |

---

### 2. Field with Lookup

Translate codes:

| id | sourcePath | targetPath | dataType | lookupTable | required |
|----|------------|------------|----------|-------------|----------|
| patient-gender | gender | gender | code | gender-lookup | TRUE |

---

### 3. Field with Transform

Modify value:

| id | sourcePath | targetPath | transformExpression | required |
|----|------------|------------|---------------------|----------|
| patient-ssn | ssn | identifier[1].value | fn.replace(value, '-', '') | FALSE |

---

### 4. Conditional Mapping

Map only when condition is true:

| id | sourcePath | targetPath | condition | required |
|----|------------|------------|-----------|----------|
| middle-name | middleName | name[0].given[1] | middleName != null && middleName != '' | FALSE |

---

### 5. Default/Constant Value

Use fixed value or context variable:

| id | sourcePath | targetPath | defaultValue | required |
|----|------------|------------|--------------|----------|
| id-system | | identifier[0].system | $ctx.settings['identifierSystem'] | TRUE |

---

### 6. Context-Based Transform

Build value from context:

| id | targetPath | transformExpression | condition | required |
|----|------------|---------------------|-----------|----------|
| managing-org | managingOrganization.reference | fn.concat('Organization/', ctx.organizationId) | ctx.organizationId != null | FALSE |

---

## Transform Functions

All available functions from the `fn` namespace:

### String Functions

| Function | Description | Example Input | Example Output |
|----------|-------------|---------------|----------------|
| `fn.uppercase(value)` | Convert to uppercase | "john" | "JOHN" |
| `fn.lowercase(value)` | Convert to lowercase | "JOHN" | "john" |
| `fn.trim(value)` | Remove whitespace | " john " | "john" |
| `fn.replace(value, old, new)` | Replace substring | "123-45-6789", "-", "" | "123456789" |
| `fn.concat(str1, str2, ...)` | Concatenate strings | "Org/", "123" | "Org/123" |
| `fn.substring(value, start, end)` | Extract substring | "Hello", 0, 4 | "Hell" |

### Date Functions

| Function | Description | Example |
|----------|-------------|---------|
| `fn.formatDate(value, 'yyyy-MM-dd')` | Format date | 2024-01-15 |
| `fn.now()` | Current timestamp | 2024-11-22T10:30:00Z |
| `fn.today()` | Current date | 2024-11-22 |

### Type Conversion

| Function | Description | Example |
|----------|-------------|---------|
| `fn.toInt(value)` | Convert to integer | "42" → 42 |
| `fn.toDouble(value)` | Convert to decimal | "3.14" → 3.14 |
| `fn.toBoolean(value)` | Convert to boolean | "true" → true |

### Utility Functions

| Function | Description | Example |
|----------|-------------|---------|
| `fn.defaultIfNull(value, default)` | Fallback value | null, "Unknown" → "Unknown" |
| `fn.isEmpty(value)` | Check if empty | "" → true |
| `fn.isNotEmpty(value)` | Check if not empty | "text" → true |

---

## Context Variables

Access runtime context in expressions:

### In Transform Expressions

Use JEXL object notation:

```
fn.concat('Organization/', ctx.organizationId)
ctx.facilityId
ctx.tenantId
ctx.settings.identifierSystem
```

### In Default Values

Use template syntax:

```
$ctx.settings['identifierSystem']
$ctx.organizationId
```

### Available Context Properties

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `ctx.organizationId` | Organization ID | "org-123" |
| `ctx.facilityId` | Facility ID | "facility-456" |
| `ctx.tenantId` | Tenant ID | "tenant-789" |
| `ctx.settings.key` | Custom settings | "urn:oid:..." |

---

## Data Types

Valid values for the `dataType` column:

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text values | "John Doe" |
| `integer` | Whole numbers | 42 |
| `decimal` | Decimal numbers | 3.14 |
| `boolean` | True/False | true |
| `date` | Date values | 2024-01-15 |
| `dateTime` | Date with time | 2024-01-15T10:30:00 |
| `code` | Coded values | "male" |
| `uri` | URIs | "http://example.com" |
| `url` | URLs | "https://example.com" |
| `id` | Identifiers | "patient-123" |
| `array` | Array of values | [...] |

---

## Validation Rules

Values for the `validator` column:

| Validator | Description | Example |
|-----------|-------------|---------|
| `notEmpty()` | Value must not be empty | |
| `regex('^\\d{9}$')` | Match pattern | SSN format |
| `range(0, 100)` | Value in range | Age 0-100 |

---

## CLI Commands

### Convert Single File

```bash
# JSON to Excel
java -jar fhir-mapper-cli.jar convert --json-to-excel input.json output.xlsx

# Excel to JSON
java -jar fhir-mapper-cli.jar convert --excel-to-json input.xlsx output.json
```

### Batch Convert Directory

```bash
# Convert all JSON files to Excel
java -jar fhir-mapper-cli.jar batch --json-to-excel ./mappings/resources ./excel-mappings

# Convert all Excel files to JSON
java -jar fhir-mapper-cli.jar batch --excel-to-json ./excel-mappings ./mappings/resources
```

### Validate Mappings

```bash
# Validate all mappings in directory
java -jar fhir-mapper-cli.jar validate ./mappings
```

### Create Template

```bash
# Generate template file
java -jar fhir-mapper-cli.jar template my-template.xlsx
```

### Interactive Mode

```bash
# Start interactive CLI
java -jar fhir-mapper-cli.jar interactive
```

---

## Programmatic Usage

### Convert in Code

```java
ExcelMappingConverter converter = new ExcelMappingConverter();

// Excel to JSON
ResourceMapping mapping = converter.excelToResourceMapping("patient.xlsx");
converter.excelToJson("patient.xlsx", "patient.json");

// JSON to Excel
converter.jsonToExcel("patient.json", "patient.xlsx");

// Batch conversion
converter.convertDirectoryToExcel("./mappings/resources", "./excel-mappings");
converter.convertDirectoryToJson("./excel-mappings", "./mappings/resources");
```

### Load and Use Mapping

```java
// Load from JSON (after conversion from Excel)
MappingLoader loader = new MappingLoader("./mappings");
MappingRegistry registry = loader.loadAll();

// Find by name (NEW!)
ResourceMapping mapping = registry.findByName("Patient JSON to FHIR Mapping");

// Or find by ID
mapping = registry.findById("patient-json-to-fhir-v1");

// Or find by source type and direction
mapping = registry.findBySourceAndDirection("PatientDTO", MappingDirection.JSON_TO_FHIR);

// Transform
TransformationEngine engine = new TransformationEngine(registry);
Patient patient = engine.jsonToFhirResource(dto, mapping, context, Patient.class);
```

---

## Validation

### Unique ID and Name Validation

The enhanced validator checks for:

✅ **Unique mapping IDs** across all mappings  
✅ **Unique mapping names** across all mappings  
✅ **Unique field IDs** within each mapping  
✅ **Unique lookup table IDs**  
✅ **Valid ID format** (alphanumeric, hyphens, underscores only)  

### Running Validation

```bash
# Validate during load
MappingLoader loader = new MappingLoader("./mappings", true); // strict=true
MappingRegistry registry = loader.loadAll(); // Throws if validation fails

# Or validate without loading
ValidationResult result = loader.validateOnly();
if (!result.isValid()) {
    for (ValidationError error : result.getErrors()) {
        System.err.println(error.getContext() + ": " + error.getMessage());
    }
}
```

### Common Validation Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Duplicate mapping ID 'x' found" | Two mappings have same ID | Change one of the IDs |
| "Duplicate mapping name 'x' found" | Two mappings have same name | Change one of the names |
| "Duplicate field mapping ID 'x'" | Two fields in same mapping have same ID | Make field IDs unique |
| "Mapping ID must contain only alphanumeric..." | Invalid characters in ID | Use only letters, numbers, hyphens, underscores |
| "Invalid FHIR path 'x'" | Path doesn't exist in FHIR resource | Check FHIR specification |

---

## Best Practices

### 1. Naming Conventions

**Mapping IDs:**
```
{resource}-{direction}-v{version}
Examples:
- patient-json-to-fhir-v1
- encounter-fhir-to-json-v2
- observation-json-to-fhir-v1
```

**Mapping Names:**
```
{Resource} {Direction} Mapping
Examples:
- Patient JSON to FHIR Mapping
- Encounter FHIR to JSON Mapping
```

**Field IDs:**
```
{resource}-{field-name}
Examples:
- patient-identifier
- patient-name-family
- patient-address-home-line1
```

---

### 2. Use Descriptions

Always fill in the `description` column to document the purpose of each field mapping.

**Good descriptions:**
- ✅ "Patient MRN identifier"
- ✅ "SSN without dashes (required format)"
- ✅ "Home address line 1, conditionally mapped"

**Poor descriptions:**
- ❌ "id"
- ❌ "field 1"
- ❌ (empty)

---

### 3. Organize Field Mappings

Group related fields together:

```
# Identifiers
patient-identifier-mrn
patient-identifier-system
patient-identifier-ssn

# Name
patient-name-family
patient-name-given-first
patient-name-given-middle

# Demographics
patient-gender
patient-birthdate
patient-marital-status
```

---

### 4. Version Control

- Keep both Excel and JSON files in version control
- Convert Excel to JSON before committing
- Use meaningful version numbers in mapping IDs

```bash
# Workflow
1. Edit mapping in Excel: patient-mapping.xlsx
2. Convert to JSON: java -jar fhir-mapper-cli.jar convert --excel-to-json patient-mapping.xlsx patient-mapping.json
3. Validate: java -jar fhir-mapper-cli.jar validate ./mappings
4. Commit both files
```

---

### 5. Test After Conversion

Always test mappings after converting from Excel:

```java
@Test
public void testPatientMapping() throws Exception {
    // Load mapping
    ResourceMapping mapping = registry.findByName("Patient JSON to FHIR Mapping");
    assertNotNull(mapping);
    
    // Test transformation
    PatientDTO dto = createTestPatient();
    Patient patient = engine.jsonToFhirResource(dto, mapping, context, Patient.class);
    
    // Verify
    assertEquals("P12345", patient.getIdentifierFirstRep().getValue());
    assertEquals("Doe", patient.getNameFirstRep().getFamily());
}
```

---

## Troubleshooting

### Excel File Won't Convert

**Problem:** "Invalid Excel format" or "Sheet not found"

**Solution:**
- Ensure file has "Mapping Info" and "Field Mappings" sheets
- Check that sheet names match exactly (case-sensitive)
- Verify file is .xlsx format, not .xls

---

### Validation Fails After Conversion

**Problem:** "Duplicate mapping ID" or "Invalid FHIR path"

**Solution:**
- Run validation: `java -jar fhir-mapper-cli.jar validate ./mappings`
- Check error messages for specific issues
- Fix in Excel and reconvert

---

### Dropdown Not Working in Excel

**Problem:** Direction or dataType dropdown doesn't appear

**Solution:**
- Make sure you're using the generated template
- Check that data validation rules weren't accidentally deleted
- Manually add validation if needed (Data > Data Validation)

---

### Can't Find Mapping by Name

**Problem:** `registry.findByName()` returns null

**Solution:**
- Verify name is exactly correct (case-sensitive)
- Check that mapping was loaded: `registry.getAllMappingNames()`
- Ensure name is unique (validation checks this)

---

## Example: Complete Patient Mapping

Here's a complete example mapping created in Excel:

**Mapping Info:**
| Property | Value |
|----------|-------|
| id | patient-complete-json-to-fhir-v1 |
| name | Complete Patient JSON to FHIR Mapping |
| version | 1.0.0 |
| direction | JSON_TO_FHIR |
| sourceType | PatientDTO |
| targetType | Patient |

**Field Mappings:**

| id | sourcePath | targetPath | dataType | transformExpression | condition | required | defaultValue | lookupTable | description |
|----|------------|------------|----------|-------------------|-----------|----------|--------------|-------------|-------------|
| patient-id | patientId | identifier[0].value | string | | | TRUE | | | Patient MRN |
| patient-id-system | | identifier[0].system | uri | | | TRUE | $ctx.settings['identifierSystem'] | | MRN system |
| patient-ssn | ssn | identifier[1].value | string | fn.replace(value, '-', '') | ssn != null && ssn != '' | FALSE | | | SSN without dashes |
| patient-name-family | lastName | name[0].family | string | | | TRUE | | | Last name |
| patient-name-given | firstName | name[0].given[0] | string | | | TRUE | | | First name |
| patient-name-middle | middleName | name[0].given[1] | string | | middleName != null | FALSE | | | Middle name |
| patient-gender | gender | gender | code | | | TRUE | | gender-lookup | Gender code |
| patient-dob | dateOfBirth | birthDate | date | | | FALSE | | | Date of birth |
| patient-managing-org | | managingOrganization.reference | string | fn.concat('Organization/', ctx.organizationId) | ctx.organizationId != null | FALSE | | | Managing organization |

Convert and use:

```bash
# Convert to JSON
java -jar fhir-mapper-cli.jar convert --excel-to-json patient-complete.xlsx patient-complete.json

# Validate
java -jar fhir-mapper-cli.jar validate ./mappings

# Use in code
ResourceMapping mapping = registry.findByName("Complete Patient JSON to FHIR Mapping");
```

---

## Additional Resources

- **FHIR Specification**: http://hl7.org/fhir/
- **JEXL Documentation**: https://commons.apache.org/proper/commons-jexl/
- **Main README**: [README.md](README.md)
- **Issues & Roadmap**: [IMPROVEMENTS.md](IMPROVEMENTS.md)

---

## FAQ

**Q: Can I use Google Sheets instead of Excel?**  
A: Yes! Google Sheets can export to .xlsx format which is compatible.

**Q: Can I have multiple mappings in one Excel file?**  
A: No, each Excel file represents one mapping. Use batch conversion for multiple mappings.

**Q: Will my Excel formulas be preserved?**  
A: No, only cell values are converted. Don't use Excel formulas in mapping files.

**Q: Can I add custom sheets to the Excel file?**  
A: Yes, but only "Mapping Info" and "Field Mappings" sheets are used for conversion.

**Q: How do I share mappings with my team?**  
A: Share both Excel (for editing) and JSON (for runtime) files in version control.

---

## Support

For issues or questions:
- GitHub Issues: [link]
- Documentation: [link]
- Email: pradyskumar@gmail.com

---

**Version**: 1.1.0  
**Last Updated**: November 2025
