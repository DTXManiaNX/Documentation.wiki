# Coding guidelines

Failing to follow these guidelines will prevent your pull request to be approved and merged.

## Packaging

* Keep all subprojects inside the same Visual Studio Solution
* Don't use <PostBuildEvent> in csproj files, but use <Target Name="AfterBuild"> if post action in needed. The advantage is that the actions are defined in a structured way (e.g. <Copy>, <Move>, <Delete>) so cleaner and no risk of end-of-line issues.
* Make sure dependencies are correct, any projects inside the solution would rebuild its dependencies if they have been touched.
* Keep all DLLs in 'Runtime\dll' subdirectory
  * Don't copy the DLL in each project. Reference directly the one in Runtime\dll
  * When you reference it, set option 'Copy Local' to False to avoid the dll to be automatically copied to the output directory, which is Runtime

## Coding

* Translations from Japanese to English are welcome, but please keep the original Japanese term as comment following the object definition (no need to have the comment at each usage of the object)
* If you add new UI elements, please create an Activity (CActXXX) and don't add the element directly in the stage (CStageXXX)
* Don't create textures dynamically in the onUpdateAndDraw function. This function is called at each frame, so this would kill the performances.
* If some text is fully dynamic, it's OK to draw it in onUpdateAndDraw, but if the same text will be displayed a lot, pre-draw it to a texture in onManagedCreateResources