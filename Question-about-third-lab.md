Source commit: https://github.com/viktoraxen/ComputerGrahpics/commit/4bcbd21fa9b1e7b95f83efcde8aa545b668dec32

we added two more buffers for counting average and frames:

```cpp
layout(binding = 2, rgba32f) uniform image2D framebuffer;       

layout(binding = 3, rgba32f) uniform image2D sqAvgBuffer;       

layout(binding = 4, r32ui) uniform uimage2D frameCountBuffer;
```

We linked them via in our cpp:

```cpp
 compute_program->setUniformValue("sqAvgBuffer", 3);
 compute_program->setUniformValue("frameCountBuffer", 4);
```

But finally we didn't achieved that frameCountBuffers actually count the number of frames fired

Here is the code of our main() in shader:

```cpp
void main(void) {
    // Convert local screen coordinates into world coordinates
    ivec2 pix = ivec2(gl_GlobalInvocationID.xy);

    uint frameCount = imageLoad(frameCountBuffer, pix).r + 1;
    
    vec2 noised_pix = pix + gold_noise(pix, frameCount) - 0.5;

    ivec2 size = imageSize(framebuffer);
    if (pix.x >= size.x || pix.y >= size.y) {
        return;
    }
    
    vec2 pos = noised_pix / (size - vec2(0.5, 0.5));
    pos = 2 * pos - vec2(1., 1.);

    // Calculate ray direction
    vec4 worldPos = vec4(pos.x, pos.y, 1.0, 1.0);
    worldPos = persp_inverse * worldPos;
    worldPos /= worldPos.w;
    worldPos.w = 0;
    worldPos = normalize(worldPos);
    vec4 dir = normalize((mat_inverse * worldPos));
    vec4 eye = (mat_inverse * vec4(0, 0, 0, 1));

    // Load previous values and increment counter
    vec4 oldColor = imageLoad(framebuffer, pix);
    vec4 oldSqAvg = imageLoad(sqAvgBuffer, pix);

    // Check variance, return if low
    vec4 variance = oldSqAvg - oldColor * oldColor;
    vec4 stdDev = sqrt(max(variance, 0.0));

// Framecounter is always 0 or 1
    // if (frameCount > 1 && all(lessThan(stdDev.rgb, (0.1 * oldColor).rgb))) {
    //     //return; 
    //     imageStore(framebuffer, pix, vec4(255, 255, 255, 1));
    //     return;
    // }

    // Trace ray and get color
    vec4 color = trace(eye, dir);

    // imageStore(framebuffer, pix, oldColor + color);
    vec4 newColor = ((frameCount - 1) * oldColor + color) / float(frameCount);
    vec4 newSqAvg = ((frameCount - 1) * oldSqAvg + color * color) / float(frameCount);

    imageStore(framebuffer, pix, newColor);
    imageStore(sqAvgBuffer, pix, newSqAvg);
    imageStore(frameCountBuffer, pix, uvec4(frameCount));
}
```