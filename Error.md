接下來在`D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv`裡面還有這個`MsgAnalysis.cs`檔案沒有重構成功，因此出現了以下的錯誤:

```
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(1,7): error CS0246: 找不到類型或命名空間名稱 'NationalInstruments' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(2,7): error CS0246: 找不到類型或命名空間名稱 'NationalInstruments' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(98,23): error CS0246: 找不到類型或命名空間名稱 'StraightEdgeReportItem' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(126,23): error CS0246: 找不到類型或命名空間名稱 'FindCircularEdgeReport' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(152,23): error CS0246: 找不到類型或命名空間名稱 'PointContour' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(176,23): error CS0246: 找不到類型或命名空間名稱 'PointContour' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(199,34): error CS0246: 找不到類型或命名空間名稱 'PointContour' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(227,23): error CS0246: 找不到類型或命名空間名稱 'RotatedRectangleContour' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(252,23): error CS0246: 找不到類型或命名空間名稱 'RectangleContour' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(316,23): error CS0246: 找不到類型或命名空間名稱 'RefFrame' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(334,28): error CS0246: 找不到類型或命名空間名稱 'PatternMatch' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MsgAnalysis.cs(383,23): error CS0246: 找不到類型或命名空間名稱 'QuantifyReportItem' (是否遺漏了 using 指示詞或組件參考?) [D:\TestCsharpMotion\SharedLibraries\mtd-share-lib-mtdcv\MtdCV.csproj]
```

請重構他，萬事拜託了!
```
using NationalInstruments.Vision;
using NationalInstruments.Vision.Analysis;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;

namespace MtdCV
{
    public static class ImgProcMsg
    {
        /// <summary>
        /// Pick double type data value from image processing contents reslut
        /// </summary>
        /// <param name="para_name"> Image processing data name </param>
        /// <param name="contents"> Image processing contents reslut </param>
        /// <returns> parameter value </returns>
        public static double GetDouble(string para_name, string[] contents)
        {
            foreach (string _p in contents)
            {
                if (_p.Contains(":") && _p.Split(':')[0] == para_name)
                {
                    return Convert.ToDouble(_p.Remove(0, _p.IndexOf(':') + 1));
                }
            }
            return 0.0;
        }


        public static double GetDouble(string procName, string para_name, string msg)
        {
            string[] contents = GetContents(procName, msg);
            if (contents == null)
                return 0.0;
            return GetDouble(para_name, contents);
        }

        /// <summary>
        /// Get specified image processing result contents in series of image processing message
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns> Specified image processing result contents </returns>
        public static string[] GetContents(string name, string msg)
        {
            string[] contents = msg.Split('\n');
            foreach (string _p in contents)
            {
                if (_p.Contains("[" + name + "]"))
                {
                    return _p.Split(',');
                }
            }
            return null;
        }

        /// <summary>
        /// Pick variable data from image processing contents reslut
        /// </summary>
        /// <param name="para_name"> Image processing data name </param>
        /// <param name="contents"> Image processing contents reslut </param>
        /// <returns></returns>
        public static string GetVar(string para_name, string[] contents)
        {
            foreach (string _p in contents)
            {
                if (_p.Contains(":") && _p.Split(':')[0] == para_name)
                {
                    return _p.Remove(0, _p.IndexOf(":") + 1);
                }
            }
            return "none";
        }

        /// <summary>
        /// Confirm if specified image processing is successly
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns> Confirm if specified image processing is successly </returns>
        public static bool IsResultOk(string name, string msg)
        {
            string[] contents = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length < 2) { return false; }
                return contents[1].Remove(0, contents[1].IndexOf(':') + 1) == "T";
            }
            return false;
        }

        /// <summary>
        /// Get straight line data from specified image processing
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns> The straight line information data </returns>
        public static StraightEdgeReportItem GetLineEdgeReport(string name, string msg)
        {
            StraightEdgeReportItem line = null;
            string[] contents = ImgProcMsg.GetContents(name, msg);
            if (contents != null)
            {
                if (ImgProcMsg.GetVar("LineFound", contents) == "T")
                {
                    line = new StraightEdgeReportItem();
                    line.StraightEdge = new LineContour();
                    line.StraightEdge.Start.X = ImgProcMsg.GetDouble("StraightEdge_StartX", contents);
                    line.StraightEdge.Start.Y = ImgProcMsg.GetDouble("StraightEdge_StartY", contents);
                    line.StraightEdge.End.X = ImgProcMsg.GetDouble("StraightEdge_EndX", contents);
                    line.StraightEdge.End.Y = ImgProcMsg.GetDouble("StraightEdge_EndY", contents);
                    line.Angle = ImgProcMsg.GetDouble("Angle", contents);
                    line.Score = ImgProcMsg.GetDouble("Score", contents);
                    line.Straightness = ImgProcMsg.GetDouble("Straightness", contents);
                }
            }
            return line;
        }

        /// <summary>
        /// Get circle data from specified image processing
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns></returns>
        public static FindCircularEdgeReport GetCircularEdgeReport(string name, string msg)
        {
            FindCircularEdgeReport circle = null;
            string[] contents = ImgProcMsg.GetContents(name, msg);
            if (contents != null)
            {
                if (ImgProcMsg.GetVar("CircleFound", contents) == "T")
                {
                    circle = new FindCircularEdgeReport();
                    circle.AvgStrength = ImgProcMsg.GetDouble("AvgStrength", contents);
                    circle.Center.X = ImgProcMsg.GetDouble("Center_X", contents);
                    circle.Center.Y = ImgProcMsg.GetDouble("Center_Y", contents);
                    circle.Radius = ImgProcMsg.GetDouble("Radius", contents);
                    circle.Roundness = ImgProcMsg.GetDouble("Roundness", contents);
                    circle.CircleFound = true;
                }
            }
            return circle;
        }

        /// <summary>
        /// Get image coordinate point data (u, v) from specified image processing
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns> Point data reference image coordinate </returns>
        public static PointContour Point(string name, string msg)
        {
            PointContour point = null;
            string[] contents = ImgProcMsg.GetContents(name, msg);
            if (contents != null)
            {
                if (contents.Length > 2)
                {
                    point = new PointContour();
                    point.X = ImgProcMsg.GetDouble("Point_X", contents);
                    point.Y = ImgProcMsg.GetDouble("Point_Y", contents);
                }
            }
            return point;
        }

        /// <summary>
        /// Get image coordinate point data (u, v) from specified image processing
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <param name="index"> The specified index of point </param>
        /// <param name="processContents"> The specified image processing result contents </param>
        /// <returns> Point data reference image coordinate </returns>
        public static PointContour Point(string name, string msg, int index, string[] processContents = null)
        {
            if (processContents == null)
            {
                processContents = ImgProcMsg.GetContents(name, msg);
            }

            PointContour point = null;
            if (processContents.Length > 2)
            {
                point = new PointContour();
                point.X = ImgProcMsg.GetDouble("Point" + index.ToString() + "_X", processContents);
                point.Y = ImgProcMsg.GetDouble("Point" + index.ToString() + "_Y", processContents);
            }
            return point;
        }

        /// <summary>
        /// Get a serial of image coordinate points data (u, v) from specified image processing
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns> A serial of points data reference image coordinate </returns>
        public static Collection<PointContour> Points(string name, string msg)
        {
            string[] contents;
            Collection<PointContour> points = null;

            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    points = new Collection<PointContour>();

                    int count = Convert.ToInt32(ImgProcMsg.GetVar("Count", contents));
                    for (int index = 0; index < count; index++)
                    {
                        points.Add(ImgProcMsg.Point(name, msg, index, contents));
                    }
                }
            }

            return points;
        }

        /// <summary>
        /// Get a RotatedRectangleContour from result message
        /// </summary>
        /// <param name="name">Image processing name</param>
        /// <param name="msg">Image processing reslut message</param>
        /// <returns></returns>
        public static RotatedRectangleContour RotatedRectangle(string name, string msg)
        {
            string[] contents = null;
            RotatedRectangleContour temp = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    temp = new RotatedRectangleContour();
                    temp.Angle = GetDouble("Angle", contents);
                    temp.Center.X = GetDouble("Center_X", contents);
                    temp.Center.Y = GetDouble("Center_Y", contents);
                    temp.Width = GetDouble("Width", contents);
                    temp.Height = GetDouble("Height", contents);
                }
            }
            return temp;
        }

        /// <summary>
        /// Get a RectangleContour from result message
        /// </summary>
        /// <param name="name">Image processing name</param>
        /// <param name="msg">Image processing reslut message</param>
        /// <returns></returns>
        public static RectangleContour Rectangle(string name, string msg)
        {
            string[] contents = null;
            RectangleContour temp = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    temp = new RectangleContour();
                    temp.Left = GetDouble("Left", contents);
                    temp.Top = GetDouble("Top", contents);
                    temp.Width = GetDouble("Width", contents);
                    temp.Height = GetDouble("Height", contents);
                }
            }
            return temp;
        }

        /// <summary>
        /// Get angle data (deg) from specified image processing
        /// </summary>
        /// <param name="name"> Image processing name </param>
        /// <param name="msg"> Image processing reslut message </param>
        /// <returns> Angle value </returns>
        public static double Angle(string name, string msg)
        {
            string[] contents = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    return ImgProcMsg.GetDouble("Angle", contents);
                }
            }
            return 0.0;
        }

        public static double Distance(string name, string msg)
        {
            string[] contents = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    return ImgProcMsg.GetDouble("Distance", contents);
                }
            }
            return 0.0;
        }

        public static double Distance(string point1_name, string point2_name, string msg)
        {
            PointContour p1 = ImgProcMsg.Point(point1_name, msg);
            PointContour p2 = ImgProcMsg.Point(point2_name, msg);
            if (p1 == null || p2 == null) { return 0.0; }
            return Math.Sqrt(Math.Pow(p1.X - p2.X, 2) + Math.Pow(p1.Y - p2.Y, 2));
        }

        /// <summary>
        /// Get specified reference frame in series of image processing message
        /// </summary>
        /// <param name="name"> Reference frame name </param>
        /// <param name="msg"> Image processing message </param>
        /// <returns> Reference frame in image </returns>
        public static RefFrame Frame(string name, string msg)
        {
            string[] contents = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    RefFrame _temp = new RefFrame();
                    _temp.frameName = name;
                    _temp.CenterX = ImgProcMsg.GetDouble("CenterX", contents);
                    _temp.CenterY = ImgProcMsg.GetDouble("CenterY", contents);
                    _temp.Angle = ImgProcMsg.GetDouble("Angle", contents);
                    return _temp;
                }
            }
            return null;
        }

        public static List<PatternMatch> GetPatternMatchResult(string name, string msg)
        {
            string[] contents = null;
            List<PatternMatch> temp = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                if (contents.Length > 2)
                {
                    temp = new List<PatternMatch>();
                    temp.Clear();
                    int counts = Convert.ToInt32(ImgProcMsg.GetVar("MatchNumber", contents));
                    for (int i = 0; i < counts; i++)
                    {
                        PatternMatch match = new PatternMatch();
                        match.Position.X = ImgProcMsg.GetDouble(i.ToString() + "_Position_X", contents);
                        match.Position.Y = ImgProcMsg.GetDouble(i.ToString() + "_Position_Y", contents);
                        match.Rotation = ImgProcMsg.GetDouble(i.ToString() + "_Rotation", contents);
                        match.Scale = ImgProcMsg.GetDouble(i.ToString() + "_Scale", contents);
                        match.Corners.Clear();
                        for (int i_corner = 0; i_corner < 4; i_corner++)
                        {
                            PointContour _p = new PointContour(ImgProcMsg.GetDouble(i.ToString() + "_Corners" + i_corner.ToString() + "_X", contents),
                                                               ImgProcMsg.GetDouble(i.ToString() + "_Corners" + i_corner.ToString() + "_Y", contents));
                            match.Corners.Add(_p);
                        }
                        match.Score = ImgProcMsg.GetDouble(i.ToString() + "_Score", contents);
                        temp.Add(match);
                    }
                }
            }
            return temp;
        }

        /// <summary>
        /// Confirm if the one-dimensional barcode detection is successful
        /// </summary>
        /// <param name="name"> The visual barcode inspecting process name </param>
        /// <param name="msg"> Image processing message </param>
        /// <returns> Check if barcode is normal </returns>
        public static bool Inspect1DBarcodeOK(string name, string msg)
        {
            string[] contents = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) != null)
            {
                return (ImgProcMsg.GetVar("InspectResult", contents) == "T");
            }
            return false;
        }

        public static QuantifyReportItem GetQuantifyReport(string name, string msg)
        {
            string[] contents = null;
            if ((contents = ImgProcMsg.GetContents(name, msg)) == null) { return null; }
            QuantifyReportItem _report = new QuantifyReportItem();
            _report.PixelArea = (int)ImgProcMsg.GetDouble("PixelArea", contents);
            _report.RelativeSize = (int)ImgProcMsg.GetDouble("RelativeSize", contents);
            _report.Mean = ImgProcMsg.GetDouble("Mean", contents);
            _report.StandardDeviation = ImgProcMsg.GetDouble("StandardDeviation", contents);
            _report.PixelRange.Minimum = ImgProcMsg.GetDouble("Minimum", contents);
            _report.PixelRange.Maximum = ImgProcMsg.GetDouble("Maximum", contents);
            return _report;
        }
    }
}



```