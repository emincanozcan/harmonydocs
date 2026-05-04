# Can TextInput gain focus after it has the visibility attribute set to Hidden or None?

No. With the **visibility** attribute set to **Hidden**, the component still occupies the layout space but disappears from the page, so it cannot gain focus. To allow the component to gain focus without changing the layout, set the **opacity** attribute to **0**.
