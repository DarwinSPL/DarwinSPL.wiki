1. Open the workflow file (darwinspl.mwe2) fromn the project plugins/de.darwinspl.install
2. Add an uriMap with the following scheme to the **standalone setup** (replace YOUR_PROJECT_NAME with the project name and YOUR_MODEL with the genmodel filename):
`		uriMap = {
			from = "platform:/plugin/YOUR_PROJECT_NAME/model/YOUR_MODEL.genmodel"
			to = "platform:/resource/YOUR_PROJECT_NAME/model/YOUR_MODEL.genmodel"
		}`

3. Register the *.genmodel within the **standalone setup using the following command:
`registerGenModelFile = "platform:/resource/YOUR_PROJECT_NAME/model/YOUR_MODEL.genmodel"`
4. Add the Ecore generation component for your model:
`	component = EcoreGenerator {
		genModel = "platform:/resource/YOUR_PROJECT_NAME/model/YOUR_MODEL.genmodel"
		srcPath = "platform:/resource/YOUR_PROJECT_NAME/src-gen"
	}`