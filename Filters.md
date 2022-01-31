This page is for explaination of filters logic


For every pin can be used filters that will check dataflow for primary or secondary features.

## Lets start
For usage of filters need to specify them right below pin like in next example:

```yaml
- name: out_data
  connection-type: mq
  attributes: ["data_out", "parsed", "publish"]
  filters:
    - metadata:
      - field-name: session_alias
        expected-value: some_session
        operation: EQUAL

```

Block 'filters:' can contain two types of blocks: `message` and `metadata`.
Metadata block can filter all messages by their metadata. It's can be timestamp or any another field like session_alias or property from map.
Message block can filter messages by their content.  
Each of those blocks can contain multiple blocks of filters. As example:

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