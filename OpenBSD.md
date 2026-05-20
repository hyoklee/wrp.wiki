# 0

* Build `wrp` using dependencies installed by `pkg_add`.

# -

* aws-cpp-sdk package doesn't exist.
* `vcpkg install aws-cpp-sdk[s3]` fails.
* ninja is 1.11. vcpk needs 1.12.

# +

* bootstrap sets ninja version.
* Modify vcpkg tool source to enforce 1.11. Change 12 to 11.