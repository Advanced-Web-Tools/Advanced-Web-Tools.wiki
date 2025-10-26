Directory Map (awt_dirMap.php)
Overview

The awt_dirMap.php file defines absolute path constants used throughout the AWT Framework.
These constants provide a centralized directory structure, ensuring that all components — including packages, data handlers, and jobs — can reliably locate their resources regardless of environment or operating system.

Constant | Description
-- | --
ROOT | The root directory of the application. All other paths are built relative to this directory.
SRC | The main source directory for AWT, pointing to the awt_src/ folder. Contains all core framework code.
CLASSES | Path to the classes/ subdirectory within the source folder, where all PHP class definitions are stored.
FUNCTIONS | Path to the functions/ subdirectory within the source folder. Contains all .fun.php utility function files.
JOBS | Path to the jobs/ subdirectory within the source folder. This folder includes initialization and background job scripts.
DATA | Path to the main awt_data/ directory, which stores runtime data, uploads, and cache.
CACHE | Path to the cache/ directory inside awt_data/. Used for storing temporary and compiled template files.
UPLOADS | Path to the uploads/ directory inside awt_data/. Used for user and package file uploads.
TEMP | Path to the temp/ directory inside awt_data/. Stores temporary files created during runtime or installation.
PACKAGES | Path to the awt_packages/ directory in the root. Contains all installed and active AWT packages (plugins, themes, or system extensions).

