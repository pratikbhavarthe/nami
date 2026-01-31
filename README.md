Nami – Interactive Shader-Driven UI in SwiftUI

Nami is a compact SwiftUI demo showcasing a dynamic, shader-enhanced card with real-time controls. It blends modern SwiftUI patterns with GPU-accelerated visuals to create a fluid, high-contrast experience optimized for Dark Mode.

Highlights
• SwiftUI-first architecture with clean state management via @State.
• Real-time animation using a high-frequency Timer to drive a circular motion path.
• Custom shader effect applied via layerEffect (using ShaderLibrary.fbp) for a rich, fluid visual.
• Interactive controls for time, noise, and strength—tune the effect live.
• Intentional Dark Mode-only design for consistent contrast and aesthetics.

How It Works
• A LinearGradient background is blurred and shaded to produce a liquid-glass-like feel.
• A Timer updates angle and computes dragp (a moving point) to feed into the shader.
• The shader uses dragp, time, noise, and strength as uniforms to modulate the visual output.
• The UI overlays a small telemetry panel and sliders for immediate feedback and control.

Getting Started
• Open the project in Xcode 15+ (or newer).
• Build and run on iOS Simulator or device.
• Use the sliders to experiment with the effect; observe the live metrics in the overlay.

Notes
• The view enforces Dark Mode using .preferredColorScheme(.dark) to preserve visual integrity.
• The shader relies on ShaderLibrary.fbp; ensure your shader sources are included and compiled.
