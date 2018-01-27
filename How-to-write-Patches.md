Writing a patch is as simple as following this format:
```C
D2Patch(D2Offset(D2TEMPLATE_DLL_FILES::NAME_OF_DLL, {
    1.07_ptr, 1.08_ptr, 1.09_ptr, 1.09b_ptr, 1.09c_ptr, 1.09d_ptr,
    1.10_ptr, 1.11_ptr, 1.11b_ptr, 1.12_ptr, 1.13c_ptr, 1.13d_ptr,
    1.14a_ptr, 1.14b_ptr, 1.14c_ptr, 1.14d_ptr
}), PATCH_TYPE, Use relative address? true/false, Number of bytes to patch)
```

And if you are accustomed to the format used in the original:
```C
{{ D2TEMPLATE_DLL_FILES::NAME_OF_DLL, {
    1.07_ptr, 1.08_ptr, 1.09_ptr, 1.09b_ptr, 1.09c_ptr, 1.09d_ptr,
    1.10_ptr, 1.11_ptr, 1.11b_ptr, 1.12_ptr, 1.13c_ptr, 1.13d_ptr,
    1.14a_ptr, 1.14b_ptr, 1.14c_ptr, 1.14d_ptr
}}, PATCH_TYPE, Use relative address? true/false, Number of bytes to patch}
```

Be warned! If any offset entry for one particular version is 0, then the game won't patch at all or will crash!

# How to intentionally prevent a patch
Sometimes, you might have interception code that only works on certain versions of the game. Instead of rewriting your code to fulfill the requirements of the two different versions, simply change the offset used for that version to D2Patch::NO_PATCH, like so:
```C
D2Patch(D2Offset(D2TEMPLATE_DLL_FILES::NAME_OF_DLL, {
    D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH,
    D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH, 1.13c_ptr, 1.13d_ptr,
    D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH, D2Patch::NO_PATCH
}), (DWORD) SomeD2Interception, true, 0),
```
Do not abuse this feature to make the game not crash on unsupported versions. Doing so will make it ambiguous as to whether a NO_PATCH is intentional. The game should crash if the version is unsupported.