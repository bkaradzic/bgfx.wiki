## Shader Creation
```
// read from somewhere
bgfx::Memory shaderData;
shaderData.data = ...;
shaderData.size = ...;

bgfx::ShaderHandle handle = bgfx::createShader( &shaderData );
```

## Program Creation
```
bgfx::ShaderHandle vertexShader = ...;
bgfx::ShaderHandle fragmentShader = ...;

bgfx::ProgramHandle program = bgfx::createProgram(vsh, fsh, false);
```