^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package huggingface_hub_cpp
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1.1.7 (2026-12-28)
------------------
* ci(github): add workflow for automated release creation
  Add a GitHub Actions workflow that triggers on pushes to the main
  branch when the commit message follows the 'new version X.Y.Z' pattern.
  The workflow extracts the version number, identifies the previous tag,
  generates a changelog from commit history, and creates a GitHub release.
* chore(deps): update curl dependency name in package.xml
  Change the dependency from `libcurl-dev` to `curl` to ensure correct
  package resolution within the build system.
* build: enable position independent code for static library
  Set the `POSITION_INDEPENDENT_CODE` property to `ON` for the project
  target to allow downstream shared libraries to link against this
  static archive without relocation errors.
* package: Added maintainer email
* Contributors: Alejandro González, Miguel Ángel González Santamarta

1.1.6 (2026-12-15)
------------------
* Add ament/colcon support (`#9 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/9>`_)
* Add package.xml for ROS 2 with `ament_cmake` and `libcurl-dev`
* Export targets via `ament_cmake` and install headers/demo following ROS 2 conventions
* Add Ubuntu 18.04 through 26.04 CI workflows and README build badges
* Contributors: Alejandro González

1.1.5 (2026-10-07)
------------------
* clangd formatter
* CI: build on Ubuntu 18.04 through 26.04
  Test each Ubuntu version in its own official container so old LTS
  releases without GitHub runners are still covered.
  Fix the portability issues this surfaced:
  - require C++17 (std::variant and <filesystem>)
  - fall back to CURL_LIBRARIES where CMake lacks the CURL::libcurl target
  - link stdc++fs on GCC < 10
  - use std::experimental::filesystem when <filesystem> is unavailable (GCC 7)
  - use the classic configure/build form that CMake 3.10 understands
* Contributors: Alejandro González

1.1.4 (2026-02-09)
------------------
* Better control-C signal handling (`#8 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/8>`_)
* Contributors: Alejandro González

1.1.3 (2025-06-27)
------------------
* Fixed refs file and better offline model handling (`#7 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/7>`_)
  * If metadata request fail, check if file exists
  * Properly commit retrieval
  * Allow the usage of outdated models if no connection
  * Refactor for offline models
* If metadata request fail, check if file exists (`#6 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/6>`_)
* Contributors: Alejandro González

1.1.2 (2025-04-14)
------------------
* Adding support to download regular files and non-gguf shards (`#5 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/5>`_)
  * log metadata response
  * adding support to regular (not Git LFS) files
  * supporting more generic files to download shards
  * new metadata function based on HF api
* Contributors: Miguel Ángel González Santamarta

1.1.1 (2025-03-17)
------------------
* Merge pull request `#4 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/4>`_ from agonzc34/better-loadingbar
  Better Loading Bar
* Merge branch 'main' into better-loadingbar
* Clang formatter
* Space progress bar calls and loading bar takes all terminal width
* Bug fix on commit change (`#3 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/3>`_)
  hf_hub_download returns a non existing file path if a file has been previous download and now the repo is on a new commit
* Commit change but not file fixed
* Contributors: Alejandro Gonzalez Canton, Alejandro González

1.1.0 (2025-03-04)
------------------
* Merge pull request `#2 <https://github.com/AI4ROS/huggingface-hub-cpp/issues/2>`_ from mgonzs13/main
  hf_hub_download_with_shards
* increasing shard name size
* removing download_shards param
* hf_hub_download_with_shards
* Contributors: Alejandro González, Miguel Ángel González Santamarta

1.0.0 (2025-02-26)
------------------
* Initial release of the C++ Hugging Face Hub port
* Add `hf_hub_download` with caching, progress bar, and Ctrl-C handling
* Add CMake package export for CURL dependency
* Add Doxygen documentation and README badges
* Contributors: Alejandro Gonzalez, Alejandro Gonzalez Canton, Alejandro González, Miguel Ángel González Santamarta
