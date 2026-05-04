# What Can I Do if the Native Texture Content Obtained from the Game Engine Is Empty After the ABR Capability Is Integrated?

**Problem**

Take Tuanjie Engine as an example. For a game app with the ABR capability integrated, the texture associated with a buffer is obtained through **GetNativeTexturePtr** in the game engine. However, the obtained texture content is empty.

**Cause analysis**

The ABR capability performs adaptive buffer resolution adjustment and draws the GLES texture after the adjustment. As a result, there is no GLES texture content for the original resolution.

**Solution**

To solve this problem, call the [HMS\_ABR\_GetScaledTexture\_GLES](https://developer.huawei.com/consumer/en/doc/harmonyos-references/_graphics_accelerate#section791920394423) API to obtain the GLES texture index after adaptive buffer resolution adjustment.

// Call the API after buffer rendering.
GLuint originTexture;
GLuint scaledTexture;
errorCode = HMS\_ABR\_GetScaledTexture\_GLES(context\_, originTexture, &scaledTexture);
if (errorCode != ABR\_SUCCESS) {
    GOLOGE("HMS\_ABR\_GetScaledTexture\_GLES execution failed, error code: %d.", errorCode);
}
