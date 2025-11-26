Track field-level transformation details for debugging and monitoring.

## Enable Tracing
```java
TransformationContext context = new TransformationContext();
context.setOrganizationId("org-123");

// Enable tracing with random UUID
context.enableTracing();

// OR with custom trace ID
context.enableTracing("trace-12345");
```

## Basic Usage
```java
ResourceMapping mapping = registry.findById("patient-json-to-fhir-v1");

try {
    Patient patient = engine.jsonToFhirResource(json, mapping, context, Patient.class);
    
    if (context.isEnableTracing()) {
        TransformationTrace trace = context.getTrace();
        
        // Print summary report
        trace.printTraceReport();
        
        // Get failed fields
        List<FieldTransformationTrace> failures = trace.failedFieldTransformationTraces();
        
        // Export as JSON
        System.out.println(trace.toString());
    }
    
} catch (Exception e) {
    // Trace available even on exception
    if (context.isEnableTracing()) {
        context.getTrace().printTraceReport();
    }
    throw e;
}
```

## Trace Report Output
```
=== Transformation Trace Report ===
Trace ID: abc-123-def-456
Mapping: PatientDTO → Patient (patient-json-to-fhir-v1)
Status: SUCCESS
Duration: 45ms
Total fields: 25
Successful: 23
Failed: 2

Failures:
  [patient-ssn] ssn
    Error: Required field is null after all transformations
    Source value: null

  [patient-middle-name] middleName
    Error: Transform failed: Expression evaluation error
    Expression: fn.uppercase(value)
    Source value: null
```

## JSON Trace Export
```java
// Get JSON representation
String traceJson = trace.toString();

// Save to file for analysis
String filename = "traces/" + trace.getTraceId() + ".json";
Files.write(Paths.get(filename), traceJson.getBytes());
```

### JSON Structure:
```json
{
  "traceId": "98c15d0e-6508-4e3b-ab46-5f4e0b1256ab",
  "source": "ComplexPatientDTO",
  "target": "Patient",
  "mappingId": "complex-patient-v1",
  "success": true,
  "errorMessage": "null",
  "startTime": 1764175004539,
  "endTime": 1764175004623,
  "duration": "84 millis",
  "fieldTransformationTraces": [
    {
      "fieldId": "patient-mrn",
      "sourcePath": "patientId",
      "targetPath": "identifier[0].value",
      "sourceValue": "MRN-12345678",
      "resultValue": "MRN-12345678",
      "expression": "null",
      "condition": "null",
      "conditionPassed": false,
      "errorMessage": "null",
      "startTime": 1764175004548,
      "endTime": 1764175004548,
      "duration": "0 millis"
    },
    {
      "fieldId": "patient-mrn-system",
      "sourcePath": "null",
      "targetPath": "identifier[0].system",
      "sourceValue": "null",
      "resultValue": "urn:oid:2.16.840.1.113883.4.1",
      "expression": "null",
      "condition": "null",
      "conditionPassed": false,
      "errorMessage": "null",
      "startTime": 1764175004548,
      "endTime": 1764175004548,
      "duration": "0 millis"
    },
    {
      "fieldId": "patient-mrn-type-code",
      "sourcePath": "null",
      "targetPath": "identifier[0].type.coding[0].code",
      "sourceValue": "null",
      "resultValue": "MR",
      "expression": "null",
      "condition": "null",
      "conditionPassed": false,
      "errorMessage": "null",
      "startTime": 1764175004548,
      "endTime": 1764175004548,
      "duration": "0 millis"
    },
    {
      "fieldId": "patient-mrn-type-system",
      "sourcePath": "null",
      "targetPath": "identifier[0].type.coding[0].system",
      "sourceValue": "null",
      "resultValue": "http://terminology.hl7.org/CodeSystem/v2-0203",
      "expression": "null",
      "condition": "null",
      "conditionPassed": false,
      "errorMessage": "null",
      "startTime": 1764175004548,
      "endTime": 1764175004548,
      "duration": "0 millis"
    },
    {
      "fieldId": "patient-ssn",
      "sourcePath": "ssn",
      "targetPath": "identifier[1].value",
      "sourceValue": "123-45-6789",
      "resultValue": "123456789",
      "expression": "fn:replace(value, '-', '')",
      "condition": "ssn != null && ssn != ''",
      "conditionPassed": true,
      "errorMessage": "null",
      "startTime": 1764175004548,
      "endTime": 1764175004568,
      "duration": "20 millis"
    },
    {...},
    {...},
    .
    .
    .
  ]
}
```

## Analyze Specific Issues
```java
TransformationTrace trace = context.getTrace();

// Find null resolutions
List<FieldTransformationTrace> nullFields = trace.getFieldTransformationTraces().stream()
    .filter(f -> f.getSourceValue() == null)
    .collect(Collectors.toList());

// Find slow transformations (>10ms)
List<FieldTransformationTrace> slowFields = trace.getFieldTransformationTraces().stream()
    .filter(f -> f.getDuration() > 10)
    .collect(Collectors.toList());

// Find failed conditions
List<FieldTransformationTrace> failedConditions = trace.getFieldTransformationTraces().stream()
    .filter(f -> f.getCondition() != null && !f.isConditionPassed())
    .collect(Collectors.toList());

// Find transformation errors
List<FieldTransformationTrace> transformErrors = trace.getFieldTransformationTraces().stream()
    .filter(f -> f.getExpression() != null && f.getErrorMessage() != null)
    .collect(Collectors.toList());
```

## Production Usage

Tracing adds ~5-10% overhead. Enable selectively:
```java
// Only for specific patients
if (patientId.equals("debug-patient-123")) {
    context.enableTracing(patientId);
}

// Only in development
if (environment.equals("dev") || environment.equals("staging")) {
    context.enableTracing();
}

// For error investigation
try {
    Patient patient = engine.jsonToFhirResource(json, mapping, context, Patient.class);
} catch (TransformationException e) {
    // Enable tracing and retry for debugging
    context.enableTracing("error-investigation-" + System.currentTimeMillis());
    Patient patient = engine.jsonToFhirResource(json, mapping, context, Patient.class);
    context.getTrace().printTraceReport();
}
```

## REST API Integration
```java
@PostMapping("/transform/patient")
public ResponseEntity<PatientResponse> transform(
        @RequestBody PatientDTO dto,
        @RequestHeader(value = "X-Enable-Trace", required = false) String enableTrace) {
    
    TransformationContext context = buildContext();
    
    // Enable tracing if requested
    if ("true".equals(enableTrace)) {
        String traceId = UUID.randomUUID().toString();
        context.enableTracing(traceId);
    }
    
    Patient patient = engine.jsonToFhirResource(dto, mapping, context, Patient.class);
    
    PatientResponse response = new PatientResponse(patient);
    
    // Include trace in response if enabled
    if (context.isEnableTracing()) {
        response.setTrace(context.getTrace());
    }
    
    return ResponseEntity.ok(response);
}
```

## Field-Level Details

Access individual field transformation details:
```java
for (FieldTransformationTrace field : trace.getFieldTransformationTraces()) {
    System.out.println("Field: " + field.getFieldId());
    System.out.println("  Source path: " + field.getSourcePath());
    System.out.println("  Target path: " + field.getTargetPath());
    System.out.println("  Source value: " + field.getSourceValue());
    System.out.println("  Result value: " + field.getResultValue());
    System.out.println("  Duration: " + field.getDuration() + "ms");
    
    if (field.getExpression() != null) {
        System.out.println("  Expression: " + field.getExpression());
    }
    
    if (field.getCondition() != null) {
        System.out.println("  Condition: " + field.getCondition());
        System.out.println("  Condition passed: " + field.isConditionPassed());
    }
    
    if (field.getErrorMessage() != null) {
        System.out.println("  ERROR: " + field.getErrorMessage());
    }
}
```