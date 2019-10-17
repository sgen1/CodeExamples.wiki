void Main()
{
	var path = @"Z:\x\MSPR.qvd";

	using (FileStream fs = File.Open(path, FileMode.Open, FileAccess.Read, FileShare.ReadWrite))
	using (BufferedStream bs = new BufferedStream(fs))
	using (StreamReader sr = new StreamReader(bs))
	{
		string line;
		while ((line = sr.ReadLine()) != null
			&& !line.Contains("\0")
		)
		{
			line.Dump();
		}
	}
}
