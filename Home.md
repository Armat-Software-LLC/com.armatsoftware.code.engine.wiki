Welcome to the Com.ArmatSoftware.Code.Engine wiki!

Quick ramp-up code for you!

`
using System;
using ArmatSoftware.Code.Engine.Compiler.Base;
using ArmatSoftware.Code.Engine.Compiler.CSharp;
using ArmatSoftware.Code.Engine.Core;

namespace Code.Engine.Test
{
	public class CustomSubject
	{
		public int id { get; set; }
		public string data { get; set; }
	}

	partial class Program
	{
		class CustomAction : IAction<CustomSubject>
		{
			public string Name { get; set; }
			public string Code { get; set; }

			public CustomAction(string name, string code)
			{
				Name = name;
				Code = code;
			}
		}

		static void Main(string[] args)
		{
			var compilerConfig = new CompilerConfiguration<CustomSubject>("Code.Engine.Test.Compiler");
			compilerConfig.Actions.Add(new CustomAction("UpdateIdAndData", "Subject.id = 20; Subject.data = \"updated\";"));

			var updateCustomObject = new CSharpCompiler<CustomSubject>().Compile(compilerConfig);

			updateCustomObject.Subject = new CustomSubject { id = 1, data = "initialized" };

			Console.WriteLine($"Before update: \"{updateCustomObject.Subject.data}\"");

			updateCustomObject.Execute();

			Console.WriteLine($"After update: \"{updateCustomObject.Subject.data}\"");
			Console.Read();
		}
	}
}
`
