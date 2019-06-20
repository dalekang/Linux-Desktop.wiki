#### 폰트를 추가로 인식시키는 방법

    import matplotlib.font_manager as fm
    
    fontPaths = ['/Library/Fonts']    # Mac font directory
    fontFiles = fm.findSystemFonts(fontpaths=fontPaths)
    fontList = fm.createFontList(fontFiles)
    fm.fontManager.ttflist.extend(fontList)

#### 이후에 절차는 ......