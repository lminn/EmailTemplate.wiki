public with sharing class TemplateSearchController {
    
    @AuraEnabled
    public static List<EmailTemplate> searchAllTemplates(String keyword) {

        String searchTerm = '%' + keyword + '%';
        List<EmailTemplate> templateList = new List<EmailTemplate>(); 

        templateList = [SELECT Id, 
                        Name, 
                        Description, 
                        FolderName 
                        FROM EmailTemplate 
                        WHERE Name like :searchTerm AND IsActive = true]; 

        System.Debug('search key' + searchTerm + templateList);

        return templateList;                                              
    }

    @AuraEnabled
    public static List<EmailTemplate> filterTemplates(String filterName) {

        System.debug('* filterTemplates ' + filterName);
        List<EmailTemplate> templateList = new List<EmailTemplate>();
        String userId = UserInfo.getUserId(); 
        
        switch on filterName {
            when 'myLightningTemplates' {
                templateList = [SELECT Id, 
                                    Name, 
                                    Description, 
                                    FolderName 
                                    FROM EmailTemplate 
                                    WHERE CreatedById = :userId 
                                    AND TemplateType != 'text' 
                                    AND IsActive = true]; 
            }
            when 'myClassicTemplates' {
                templateList = [SELECT Id, 
                                    Name, 
                                    Description, 
                                    FolderName 
                                    FROM EmailTemplate 
                                    WHERE CreatedById = :userId 
                                    AND TemplateType = 'text' 
                                    AND IsActive = true]; 
            }
            when 'lightningTemplates' {
                templateList = [SELECT Id, 
                                    Name, 
                                    Description, 
                                    FolderName 
                                    FROM EmailTemplate 
                                    WHERE TemplateType != 'text' 
                                    AND IsActive = true];
            }
            when 'classicTemplates' {
                templateList = [SELECT Id, 
                                    Name, 
                                    Description, 
                                    FolderName 
                                    FROM EmailTemplate 
                                    WHERE TemplateType = 'text' 
                                    AND IsActive = true];
            }
        } 

        System.Debug('temp lsit' + templateList);
        return templateList;

    }

}
