Big change in Qt5:
* https://www.phoronix.com/scan.php?page=news_item&px=MTE4NTk
* https://xcb.freedesktop.org/opengl/
* http://doc.qt.io/qt-5/linux-requirements.html

if XCB_USE_GLX and XCB_USE_EGL are not defined you get the following error:
* QXcbIntegration: Cannot create platform OpenGL context, neither GLX nor EGL are enabled 

Look at the code here:
* https://gitlab.com/pteam/korvins-qtbase/blob/29fda24ca8abdf7179139f1f7f74f9147edddfac/src/plugins/platforms/xcb/qxcbintegration.cpp

Why XCB_USE_GLX is not defined in our case?