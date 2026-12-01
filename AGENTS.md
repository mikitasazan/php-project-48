## Code Review Rules

- For nested inputs, compare equivalent JSON and YAML in each affected format. The same change must produce the same diff and key order.
- Check deletion of a null-valued key and addition of a key set to null. The formatter must preserve the difference between an absent key and a present null.
