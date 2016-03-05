This wiki will outline the methods used to upload and displaying the URDF file for the DB maintenance user.
# Overview
The concept of uploading a file is currently defined as selecting a single or multiple desired URDF file and saving it to a database with some specified meta data. Once the URDF has been recognized by our system it will then process it and provide an sample of the component(sensor) or robot body presented in the URDF on screen.

# Displaying the URDF file
Selected sensors/object will retrieve the URDF using one of the upload methods below. Which will then use our URDF-Unity converter to get a game object that can be displayed in game.

# Uploading Process
This process will require usage of Unity's EditorUtility class and specifically the SaveFilePanel and OpenFilePanel. SavefilePanel will be used in the event the user wants to enter raw URDF data by entering the text manually or pasting it into our environment. Using SaveFilePanel we will be able to create a new file with the content inputted. The other option would be to use a OpenFilePanel to select an existing URDF file that will allow us to upload to the server. We will than use Unity's WWW object to upload 

## Using SaveFilePanel

`        
        // Opens a file selection dialog for a PNG file and saves a selected texture to the file.

	import System.IO;

	class EditorUtilitySaveFilePanel {

		@MenuItem("Examples/Save Texture to file")
		static function Apply () {

			var texture : Texture2D = Selection.activeObject as Texture2D;
			if (texture == null) {
				EditorUtility.DisplayDialog(
					"Select Texture",
					"You Must Select a Texture first!",
					"Ok");
				return;
			}

			var path = EditorUtility.SaveFilePanel(
					"Save texture as PNG",
					"",
					texture.name + ".png",
					"png");

			if(path.Length != 0) {
				// Convert the texture to a format compatible with EncodeToPNG
				if(texture.format != TextureFormat.ARGB32 && texture.format != TextureFormat.RGB24){
					var newTexture = Texture2D(texture.width, texture.height);
					newTexture.SetPixels(texture.GetPixels(0),0);
					texture = newTexture;
				}
				var pngData = texture.EncodeToPNG();
				if (pngData != null)
					File.WriteAllBytes(path, pngData);
			}
		}
	}`

## Using OpenFilePanel

`	
        // Opens a file selection dialog for a PNG file and overwrites any
	// selected texture with the contents.

	class EditorUtilityOpenFilePanel {
		@MenuItem("Examples/Overwrite Texture")
		static function Apply () {
			var texture : Texture2D = Selection.activeObject;
			if (texture == null) {
				EditorUtility.DisplayDialog(
					"Select Texture",
					"You Must Select a Texture first!",
					"Ok");
				return;
			}
			var path = EditorUtility.OpenFilePanel(
					"Overwrite with png",
					"",
					"png");
			if (path.Length != 0) {
				var www = WWW("file:///" + path);
				www.LoadImageIntoTexture(texture);
			}
		}
	}`

## Using WWW object

`
        // Get the latest webcam shot from outside "Friday's" in Times Square
	using UnityEngine;
	using System.Collections;

	public class ExampleClass : MonoBehaviour {
		public string url = "http://images.earthcam.com/ec_metros/ourcams/fridays.jpg";
		IEnumerator Start() {
			WWW www = new WWW(url);
			yield return www;
			Renderer renderer = GetComponent<Renderer>();
			renderer.material.mainTexture = www.texture;
		}
	}`

`
        // This is a code snip-it from the [example](http://forum.unity3d.com/threads/2-simple-scripts-to-upload-files-to-a-http-server-and-free-hosting-recommendation.144261/)

        //this way you could enlist outstanding levels just by posting the levels code on a blog or forum, this way its easier to share, without the need of user accounts or install procedures
        WWWForm form = new WWWForm();
 
        print("form created ");
       
        form.AddField("action", "level upload");
 
        form.AddField("file","file");
 
        form.AddBinaryData ( "file", levelData, fileName,"text/xml");
 
        print("binary data added ");
        //change the url to the url of the php file
        WWW w = new WWW("http://www.yourdomainname.com/LevelUpload.php",form);
        print("www created");
 
        yield return w;
` 
# References
* http://docs.unity3d.com/ScriptReference/EditorUtility.OpenFilePanel.html
* http://docs.unity3d.com/ScriptReference/EditorUtility.SaveFilePanel.html
* http://forum.unity3d.com/threads/2-simple-scripts-to-upload-files-to-a-http-server-and-free-hosting-recommendation.144261/
* http://docs.unity3d.com/ScriptReference/WWW.html