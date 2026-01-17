0. Prereqs (do once)
Visual Studio 2022 installed with “Desktop development with C++”.
Git for Windows installed (so git works in a terminal).
If both are done, go on.

1. Pick a location for vcpkg
Let’s put it here (simple and clean):

C:\dev\vcpkg
(You can use another folder, but remember it.)

2. Open a terminal
Open x64 Native Tools Command Prompt for VS 2022
(so you get MSVC env — compiler, cl.exe, etc.)

Then run:

cd C:\dev
git clone https://github.com/microsoft/vcpkg
cd vcpkg
Now you’re inside C:\dev\vcpkg.

3. Bootstrap vcpkg
This builds the vcpkg executable.

.\bootstrap-vcpkg.bat
After this you should have:

C:\dev\vcpkg\vcpkg.exe
If you see errors: usually Git not installed or VS tools missing.

4. Integrate with Visual Studio
This is the “make VS auto-find packages” step.

.\vcpkg integrate install
What “integrate” means (quick): vcpkg tells VS: “when a project is x64, also look in my include/lib folders.” → so you don’t have to set include/lib paths manually.

5. Install the libs you need
Your file uses GLFW + GLEW + GLM, so install all 3 for x64:

.\vcpkg install glfw3:x64-windows
.\vcpkg install glew:x64-windows
.\vcpkg install glm:x64-windows
x64-windows = the “triplet”.
Triplet = build variant (arch + OS). Example: x86-windows, x64-windows, x64-windows-static. You must match it with your VS project platform.

If later VS is set to Win32/x86 and you forget and build — it will fail. Keep everything x64.

6. Make the Visual Studio project
Open VS 2022
Create a new project → Empty Project (C++)
Name it e.g. BlackHole
Very important: top toolbar → x64 (not Win32)
Right-click Source Files → Add → Existing Item… → pick your kavan_BlackHole.cpp
Because you ran vcpkg integrate install, you do not need to add include/lib dirs manually — VS will see:

<GL/glew.h>
<GLFW/glfw3.h>
<glm/glm.hpp>
right away.

7. One code tweak (MSVC)
In your file add near the top:

#include <limits>
#include <cmath>
(MSVC likes explicit headers.)

Also add before creating the window:

glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
glfwWindowHint(GLFW_OPENGL_CORE_PROFILE, GLFW_OPENGL_CORE_PROFILE);
so your #version 330 core shaders don’t complain.

8. Build & run
Build → Build Solution
Debug → Start Without Debugging (Ctrl+F5)
If it says “cannot find glfw3.dll/glew32.dll”:

check vcpkg integrate install ran fine
or copy the DLLs from
C:\dev\vcpkg\installed\x64-windows\bin\ → into your project’s x64\Debug\
9. Later / extra
New lib? e.g. .\vcpkg install assimp:x64-windows
New machine? just re-clone vcpkg, re-bootstrap, re-integrate.
That’s the whole flow. You can paste these commands as-is and it should work.
