1. citylist.json


    这个文件的数据是城市列表，数据来自 http://datacenter.mep.gov.cn/report/air_daily/airCityMain.jsp 中列出的内地城市，以及香港特别行政区，澳门特别行政区，台北市，高雄市。

2. citylocation.amap.json


    这个文件的数据是各个城市的经纬度坐标，适用于高德地图。格式是:
`{
"北京": {`
        `"point": {`
            `"y": 3990498.9,`
            `"x": 11640528.5`
        `}`
    `}
}`