
# Fonctionnement:

 Le dossier Repository hérite du dossier Models situé dans le src il permet de construire les fonctions necessaire à la production des requetes auxquels y correspond. 



# Exemple


Le Fileclasse.php herite de FileRepository.php  La construction se fait dons en heritant de la class qui elle meme fait appel au CoreSql.



 exemple la fonction addfile herite des setters de la class comme en temoigne l'exemple : 


 




Public function addFile($_file, $_configForm, $_destination, $_comment)
    {
        $directoryDestination = CoreFile::testStaticDirectory($_destination);

        $pathDirectory = $directoryDestination['SQL_PATH'];

        foreach($_configForm as $type => $arrayType) {
            if($type == "input")
                foreach($arrayType as $arrayData){
                    if($arrayData["type"] == "file")
                        $tmpAuthorisedFormat[] = $arrayData['format'];
                }
        }
        if(empty($tmpAuthorisedFormat)){
            return 0;
        }
        foreach($tmpAuthorisedFormat as $value) {
            $value = strtoupper($value) . " " . strtolower($value);
            $authorisedFormat = explode(' ', $value);
        }

        $_tmpArrayContainer = [];
        $_tmpArrayContainerByInput = [];
        foreach($_file as $inputName => $content){
            foreach($content as $type => $arraysValue)
                foreach($arraysValue as $key => $value)
                    $_tmpArrayContainer[$key][] = [
                        $type => $value
                    ];
            $_tmpArrayContainerByInput[$inputName] = $_tmpArrayContainer;
        }

        $_tmpArrayFormated = [];
        $arrayFiles = [];
        foreach($_tmpArrayContainerByInput as $inputName => $content)
            foreach ($content as $row) {
                foreach ($row as $arrayData)
                    foreach ($arrayData as $type => $value)
                        $_tmpArrayFormated[$type] = $value;
                $arrayFiles[$inputName][] = $_tmpArrayFormated;
            }

        $arrayObject = [];
        foreach($arrayFiles as $inputName => $files){
            foreach($files as $file){
                if(!is_uploaded_file($file["tmp_name"]) ){
                    return [
                        "CODE_ERROR" => 1,
                        "MESSAGE" => "TMP_FILE_IS_NOT_FOUND",
                        "FILE_AFTER_PROCESS" => $files,
                        "FILE_SEND" =>$_file
                    ];
                }
                $fileExtension = strtolower(substr(strrchr($file['name'], '.'),1));
                $fileName = uniqid('file_', false)."_".date("Y-m-d").".".$fileExtension;
                if (in_array($fileExtension, $authorisedFormat) ) {
                    if(!move_uploaded_file($file["tmp_name"], $directoryDestination['SERVER_PATH'].$fileName) ){
                        return [
                            "CODE_ERROR" => 3,
                            "MESSAGE" => "ERROR_UPLOAD_FILE_IN_FOLDER : ".$directoryDestination['SERVER_PATH'],
                            "FILE_AFTER_PROCESS" => $files,
                            "FILE_SEND" => $_file
                        ];
                    }
                    $file = new File();
                    $file->setType(1);
                    $file->setPath($directoryDestination['SQL_PATH']);
                    $file->setName($fileName);
                    $file->setComment($_comment);
                    $file->setTag();
                    $file->save();
                    $arrayObject[] = $file;
                } else {
                    return [
                        'CODE_ERROR' => 2,
                        'MESSAGE' => 'FORBIDEN FORMAT, detected : '.$fileExtension.', expected :'.implode(', ',$authorisedFormat),
                        'FILE_AFTER_PROCESS' => $files,
                        'FILE_SEND' => $_file
                    ];
                }

            }
        }
        $returnArrayObject = [];
        foreach($arrayObject as $file){
            $returnArrayObject[] = $this->getFileByTag($file->getTag());
        }
        return $returnArrayObject;
    } 







