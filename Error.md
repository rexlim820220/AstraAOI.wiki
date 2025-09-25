
```
using System;
using System.Collections.Generic;

namespace MtdCV.Analysis
{
    // 🔧 Placeholder 類別
    public class PointContour
    {
        public double X { get; set; }
        public double Y { get; set; }

        public PointContour() { }

        public PointContour(double x, double y)
        {
            X = x;
            Y = y;
        }
    }

    public class LineContour
    {
        public PointContour Start { get; set; } = new PointContour();
        public PointContour End { get; set; } = new PointContour();
    }

    public class StraightEdgeReportItem
    {
        public LineContour StraightEdge { get; set; }
        public double Angle { get; set; }
        public double Score { get; set; }
        public double Straightness { get; set; }
    }

    public class FindCircularEdgeReport
    {
        public PointContour Center { get; set; } = new PointContour();
        public double Radius { get; set; }
        public double AvgStrength { get; set; }
        public double Roundness { get; set; }
        public bool CircleFound { get; set; }
    }

    public class RefFrame
    {
        public string frameName { get; set; }
        public double CenterX { get; set; }
        public double CenterY { get; set; }
        public double Angle { get; set; }
    }

    public class PatternMatch
    {
        public PointContour Position { get; set; } = new PointContour();
        public double Rotation { get; set; }
        public double Scale { get; set; }
        public double Score { get; set; }
        public List<PointContour> Corners { get; set; } = new List<PointContour>();
    }

    public class QuantifyReportItem
    {
        public int PixelArea { get; set; }
        public int RelativeSize { get; set; }
        public double Mean { get; set; }
        public double StandardDeviation { get; set; }
        public PixelRange PixelRange { get; set; } = new PixelRange();
    }

    public class PixelRange
    {
        public double Minimum { get; set; }
        public double Maximum { get; set; }
    }

    // 🧠 核心邏輯
    public static class ImgProcMsg
    {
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
            if (contents == null) return 0.0;
            return GetDouble(para_name, contents);
        }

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

        public static bool IsResultOk(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null && contents.Length >= 2)
            {
                return contents[1].Remove(0, contents[1].IndexOf(':') + 1) == "T";
            }
            return false;
        }

        public static StraightEdgeReportItem GetLineEdgeReport(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null && GetVar("LineFound", contents) == "T")
            {
                return new StraightEdgeReportItem
                {
                    StraightEdge = new LineContour
                    {
                        Start = new PointContour(GetDouble("StraightEdge_StartX", contents), GetDouble("StraightEdge_StartY", contents)),
                        End = new PointContour(GetDouble("StraightEdge_EndX", contents), GetDouble("StraightEdge_EndY", contents))
                    },
                    Angle = GetDouble("Angle", contents),
                    Score = GetDouble("Score", contents),
                    Straightness = GetDouble("Straightness", contents)
                };
            }
            return null;
        }

        public static FindCircularEdgeReport GetCircularEdgeReport(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null && GetVar("CircleFound", contents) == "T")
            {
                return new FindCircularEdgeReport
                {
                    AvgStrength = GetDouble("AvgStrength", contents),
                    Center = new PointContour(GetDouble("Center_X", contents), GetDouble("Center_Y", contents)),
                    Radius = GetDouble("Radius", contents),
                    Roundness = GetDouble("Roundness", contents),
                    CircleFound = true
                };
            }
            return null;
        }

        public static double Distance(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null && contents.Length > 2)
            {
                return GetDouble("Distance", contents);
            }
            return 0.0;
        }

        public static double Distance(string point1_name, string point2_name, string msg)
        {
            PointContour p1 = Point(point1_name, msg);
            PointContour p2 = Point(point2_name, msg);
            if (p1 == null || p2 == null) return 0.0;
            return Math.Sqrt(Math.Pow(p1.X - p2.X, 2) + Math.Pow(p1.Y - p2.Y, 2));
        }

        public static PointContour Point(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null)
            {
                double x = GetDouble("X", contents);
                double y = GetDouble("Y", contents);
                return new PointContour(x, y);
            }
            return null;
        }

        public static RefFrame Frame(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null && contents.Length > 2)
            {
                return new RefFrame
                {
                    frameName = name,
                    CenterX = GetDouble("CenterX", contents),
                    CenterY = GetDouble("CenterY", contents),
                    Angle = GetDouble("Angle", contents)
                };
            }
            return null;
        }

        public static List<PatternMatch> GetPatternMatchResult(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents != null && contents.Length > 2)
            {
                var temp = new List<PatternMatch>();
                int counts = Convert.ToInt32(GetVar("MatchNumber", contents));
                for (int i = 0; i < counts; i++)
                {
                    var match = new PatternMatch
                    {
                        Position = new PointContour(GetDouble($"{i}_Position_X", contents), GetDouble($"{i}_Position_Y", contents)),
                        Rotation = GetDouble($"{i}_Rotation", contents),
                        Scale = GetDouble($"{i}_Scale", contents),
                        Score = GetDouble($"{i}_Score", contents)
                    };
                    for (int j = 0; j < 4; j++)
                    {
                        match.Corners.Add(new PointContour(
                            GetDouble($"{i}_Corners{j}_X", contents),
                            GetDouble($"{i}_Corners{j}_Y", contents)
                        ));
                    }
                    temp.Add(match);
                }
                return temp;
            }
            return null;
        }

        public static bool Inspect1DBarcodeOK(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            return contents != null && GetVar("InspectResult", contents) == "T";
        }

        public static QuantifyReportItem GetQuantifyReport(string name, string msg)
        {
            string[] contents = GetContents(name, msg);
            if (contents == null) return null;

            return new QuantifyReportItem
            {
                PixelArea = (int)GetDouble("PixelArea", contents),
                RelativeSize = (int)GetDouble("RelativeSize", contents),
                Mean = GetDouble("Mean", contents),
                StandardDeviation = GetDouble("StandardDeviation", contents),
                PixelRange =


```