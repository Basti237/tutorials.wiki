### Map<String, Map<String, String>> Serialisieren
* Wwobei die Keys jeweils String-Identifier sind und der Value der inneren Map als JSON-Content anzusehen ist. Der Content kann entsprechend unter anderem wie folgt ausschauen:
* `"Ein String"`
* `50`
* `{"key": "Mein Objekt"}`
* `["Mein", "Array"]`

```java
public class MySerializer extends JsonSerializer<HashMap<String, Map<String, String>>> {
    
    @Override
    public void serialize(HashMap<String, Map<String, String>> map, JsonGenerator jgen, SerializerProvider provider) throws IOException, JsonProcessingException {
        jgen.writeStartObject();
        for (Entry<String, Map<String, String>> entry : map.entrySet()) {
            jgen.writeFieldName(entry.getKey());
            // Write value as raw data, since it's already JSON text
            jgen.writeStartObject();
            for (Entry<String, String> entry2 : entry.getValue().entrySet()) {
                jgen.writeFieldName(entry2.getKey());
                jgen.writeRawValue(entry2.getValue());
            }
            jgen.writeEndObject();
        }
        jgen.writeEndObject();
        return;
    }
}
```

### JSON-Objekt im BE als String behandeln
* Über REST-Schnittstelle entgegen nehmen und als String weiterbehandeln => `JsonExample` ist das TransferObjekt
```java
public class JsonExample {
    private Object value;

    @JsonRawValue
    public String getValue() {
      return value == null ? null : value.toString();
    }

    public void setValue(JsonNode node) {
      this.value = node;
    }
}
```