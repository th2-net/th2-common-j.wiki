This page is for explaination of filters logic


For every pin can be used filters that will check dataflow for primary or secondary features.
For usage of filters need to specify them right below pin like in next example:

```
- name: out_data
  connection-type: mq
  attributes: ["data_out", "parsed", "publish"]
  filters:
    - metadata:
      - field-name: session_alias
        expected-value: some_session
        operation: EQUAL

```

```yaml
filters:
  filters:
    - metadata:
      - field-name: session_alias
        expected-value: fix-client
        operation: NOT_EQUAL
      - field-name: session_alias
        expected-value: fix-client2
        operation: EQUAL
```