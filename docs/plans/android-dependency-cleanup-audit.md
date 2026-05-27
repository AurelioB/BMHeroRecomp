# BMHero Android Dependency Cleanup Audit

```
## top
path: /home/hermes/Projects/personal/BMHeroRecomp
branch/status:
## android-port
 M CMakeLists.txt
 m lib/N64ModernRuntime
 m lib/RecompFrontend
 M lib/SlotMap/slot_map.h
 m lib/bmhero
 m lib/rt64
 M patches/required_patches.c
 M src/main/main.cpp
?? .hermes.md
?? android/
?? src/android/

HEAD: 400f4c0

remotes:
origin	git@github.com:RevoSucks/BMHeroRecomp.git (fetch)
origin	git@github.com:RevoSucks/BMHeroRecomp.git (push)

diff stat:
 CMakeLists.txt             | 102 +++++++++++++++++++++++++---------
 lib/N64ModernRuntime       |   0
 lib/RecompFrontend         |   0
 lib/SlotMap/slot_map.h     |   9 ++-
 lib/bmhero                 |   0
 lib/rt64                   |   0
 patches/required_patches.c |  25 ++++++++-
 src/main/main.cpp          | 135 ++++++++++++++++++++++++++++++++++++++++-----
 8 files changed, 230 insertions(+), 41 deletions(-)

name status:
M	CMakeLists.txt
M	lib/N64ModernRuntime
M	lib/RecompFrontend
M	lib/SlotMap/slot_map.h
M	lib/bmhero
M	lib/rt64
M	patches/required_patches.c
M	src/main/main.cpp

ignore-space stat:
 CMakeLists.txt             | 102 +++++++++++++++++++++++++---------
 lib/N64ModernRuntime       |   0
 lib/RecompFrontend         |   0
 lib/SlotMap/slot_map.h     |   9 ++-
 lib/bmhero                 |   0
 lib/rt64                   |   0
 patches/required_patches.c |  25 ++++++++-
 src/main/main.cpp          | 135 ++++++++++++++++++++++++++++++++++++++++-----
 8 files changed, 230 insertions(+), 41 deletions(-)
```

```
## N64ModernRuntime
path: /home/hermes/Projects/personal/BMHeroRecomp/lib/N64ModernRuntime
branch/status:
## HEAD (no branch)
 ? N64Recomp
 M ultramodern/include/ultramodern/ultramodern.hpp
 M ultramodern/src/events.cpp

HEAD: ca568b6

remotes:
origin	git@github.com:N64Recomp/N64ModernRuntime.git (fetch)
origin	git@github.com:N64Recomp/N64ModernRuntime.git (push)

diff stat:
 ultramodern/include/ultramodern/ultramodern.hpp |  2 ++
 ultramodern/src/events.cpp                      | 14 ++++++++++++++
 2 files changed, 16 insertions(+)

name status:
M	ultramodern/include/ultramodern/ultramodern.hpp
M	ultramodern/src/events.cpp

ignore-space stat:
 ultramodern/include/ultramodern/ultramodern.hpp |  2 ++
 ultramodern/src/events.cpp                      | 14 ++++++++++++++
 2 files changed, 16 insertions(+)
```

```
## RecompFrontend
path: /home/hermes/Projects/personal/BMHeroRecomp/lib/RecompFrontend
branch/status:
## HEAD (no branch)
 M lib/SlotMap/slot_map.h
 M recompinput/CMakeLists.txt
 M recompui/CMakeLists.txt
 M recompui/src/base/ui_launcher.cpp
 M recompui/src/util/file.cpp

HEAD: b3b7ebb

remotes:
origin	git@github.com:N64Recomp/RecompFrontend.git (fetch)
origin	git@github.com:N64Recomp/RecompFrontend.git (push)

diff stat:
 lib/SlotMap/slot_map.h            |  9 ++++++++-
 recompinput/CMakeLists.txt        |  2 +-
 recompui/CMakeLists.txt           |  2 +-
 recompui/src/base/ui_launcher.cpp | 14 ++++++++++++--
 recompui/src/util/file.cpp        |  7 ++++++-
 5 files changed, 28 insertions(+), 6 deletions(-)

name status:
M	lib/SlotMap/slot_map.h
M	recompinput/CMakeLists.txt
M	recompui/CMakeLists.txt
M	recompui/src/base/ui_launcher.cpp
M	recompui/src/util/file.cpp

ignore-space stat:
 lib/SlotMap/slot_map.h            |  9 ++++++++-
 recompinput/CMakeLists.txt        |  2 +-
 recompui/CMakeLists.txt           |  2 +-
 recompui/src/base/ui_launcher.cpp | 14 ++++++++++++--
 recompui/src/util/file.cpp        |  7 ++++++-
 5 files changed, 28 insertions(+), 6 deletions(-)
```

```
## rt64
path: /home/hermes/Projects/personal/BMHeroRecomp/lib/rt64
branch/status:
## HEAD (no branch)
 M CMakeLists.txt
 M src/common/rt64_user_paths.cpp
 m src/contrib/nativefiledialog-extended
 m src/contrib/plume
 M src/hle/rt64_application_window.cpp
 M src/hle/rt64_rsp.cpp
 M src/render/rt64_texture_cache.cpp

HEAD: f647df1

remotes:
origin	git@github.com:rt64/rt64.git (fetch)
origin	git@github.com:rt64/rt64.git (push)

diff stat:
 CMakeLists.txt                        | 16 ++++++++++++++--
 src/common/rt64_user_paths.cpp        | 10 +++++++++-
 src/contrib/nativefiledialog-extended |  0
 src/contrib/plume                     |  0
 src/hle/rt64_application_window.cpp   | 21 ++++++++++++++++-----
 src/hle/rt64_rsp.cpp                  |  7 +++++++
 src/render/rt64_texture_cache.cpp     |  4 +++-
 7 files changed, 49 insertions(+), 9 deletions(-)

name status:
M	CMakeLists.txt
M	src/common/rt64_user_paths.cpp
M	src/contrib/nativefiledialog-extended
M	src/contrib/plume
M	src/hle/rt64_application_window.cpp
M	src/hle/rt64_rsp.cpp
M	src/render/rt64_texture_cache.cpp

ignore-space stat:
 CMakeLists.txt                        | 16 ++++++++++++++--
 src/common/rt64_user_paths.cpp        | 10 +++++++++-
 src/contrib/nativefiledialog-extended |  0
 src/contrib/plume                     |  0
 src/hle/rt64_application_window.cpp   | 21 ++++++++++++++++-----
 src/hle/rt64_rsp.cpp                  |  7 +++++++
 src/render/rt64_texture_cache.cpp     |  4 +++-
 7 files changed, 49 insertions(+), 9 deletions(-)
```

```
## nativefiledialog-extended
path: /home/hermes/Projects/personal/BMHeroRecomp/lib/rt64/src/contrib/nativefiledialog-extended
branch/status:
## HEAD (no branch)
 M CMakeLists.txt
 M src/CMakeLists.txt
?? src/nfd_null.cpp

HEAD: 17b6e8c

remotes:
origin	git@github.com:btzy/nativefiledialog-extended (fetch)
origin	git@github.com:btzy/nativefiledialog-extended (push)

diff stat:
 CMakeLists.txt     | 2 ++
 src/CMakeLists.txt | 4 ++++
 2 files changed, 6 insertions(+)

name status:
M	CMakeLists.txt
M	src/CMakeLists.txt

ignore-space stat:
 CMakeLists.txt     | 2 ++
 src/CMakeLists.txt | 4 ++++
 2 files changed, 6 insertions(+)
```

```
## plume
path: /home/hermes/Projects/personal/BMHeroRecomp/lib/rt64/src/contrib/plume
branch/status:
## HEAD (no branch)
 M CMakeLists.txt
 M plume_render_interface_types.h
 M plume_vulkan.cpp

HEAD: 51b1ad4

remotes:
origin	git@github.com:renderbag/plume.git (fetch)
origin	git@github.com:renderbag/plume.git (push)

diff stat:
 CMakeLists.txt                 |  2 +-
 plume_render_interface_types.h |  4 +-
 plume_vulkan.cpp               | 93 ++++++++++++++++++++++++++++++++++++++++++
 3 files changed, 96 insertions(+), 3 deletions(-)

name status:
M	CMakeLists.txt
M	plume_render_interface_types.h
M	plume_vulkan.cpp

ignore-space stat:
 CMakeLists.txt                 |  2 +-
 plume_render_interface_types.h |  4 +-
 plume_vulkan.cpp               | 93 ++++++++++++++++++++++++++++++++++++++++++
 3 files changed, 96 insertions(+), 3 deletions(-)
```

```
## bmhero-decomp
path: /home/hermes/Projects/personal/BMHeroRecomp/lib/bmhero
branch/status:
## HEAD (no branch)
 M src/unk_bin_0_2.c

HEAD: a07c57e

remotes:
origin	git@github.com:Bomberhackers/bmhero.git (fetch)
origin	git@github.com:Bomberhackers/bmhero.git (push)

diff stat:
 src/unk_bin_0_2.c | 10 ++++++++++
 1 file changed, 10 insertions(+)

name status:
M	src/unk_bin_0_2.c

ignore-space stat:
 src/unk_bin_0_2.c | 10 ++++++++++
 1 file changed, 10 insertions(+)
```
