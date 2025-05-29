Support for the Inventor SoGtk GUI toolkit has been added for the **MleIvStage** component.

~~~~~
cd $MLE_HOME/Parts/stages/inventor/build/gtk
cmake -Hivstage_runtime -Bivstage_runtime_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~
