@IsTest
private with sharing class TemplateSearchControllerTest {
    
    @TestSetup
    static void makeData() {

        // Private Email Template
        String privateFolderId = UserInfo.getUserId();

        EmailTemplate privateTemplate = new EmailTemplate (
            DeveloperName = 'AddressVerification', 
            FolderId = privateFolderId, 
            IsActive = true,
            TemplateType= 'Custom', 
            Name = 'Address Verification');

        insert privateTemplate; 

        // Public Email Template
        String publicFolderId = UserInfo.getOrganizationId();

        EmailTemplate publicTemplate = new EmailTemplate (
            DeveloperName = 'WelcomeLetter', 
            FolderId = publicFolderId, 
            IsActive = true,
            TemplateType= 'Custom', 
            Name = 'Welcome Letter');

        insert publicTemplate;
        
        // Classic Email Template
        EmailTemplate classicTemplate = new EmailTemplate (
            DeveloperName = 'ClassicCase', 
            FolderId = publicFolderId, 
            IsActive = true,
            TemplateType= 'Text', 
            Name = 'Classic Case');

        insert classicTemplate;
    }

    @isTest(SeeAllData=false)
    private static void search_template_by_keyword() {
        String keyword = 'Welcome';
        
        Test.startTest();
        TemplateSearchController tsc = new TemplateSearchController(); 
        List<EmailTemplate> templates = tsc.searchAllTemplates(keyword);
        Test.stopTest(); 

        System.assert(templates.size() > 0);
        
    }

    @isTest(SeeAllData=false)
    private static void filter_my_templates() {
        
        Test.startTest();
        TemplateSearchController tsc = new TemplateSearchController(); 
        List<EmailTemplate> myTemplates = tsc.filterTemplates('myTemplates');
        Test.stopTest(); 

        EmailTemplate temp = myTemplates[0]; 
        System.assertEquals('Address Verification', temp.Name);
        System.assert(myTemplates.size() > 0);
        
    }

    @isTest(SeeAllData=false)
    private static void filter_lightning_templates() {
        
        Test.startTest();
        TemplateSearchController tsc = new TemplateSearchController(); 
        List<EmailTemplate> lightningTemplates = tsc.filterTemplates('lightningTemplates');
        Test.stopTest(); 

        System.assert(lightningTemplates.size() > 0);
        
    }

    @isTest(SeeAllData=false)
    private static void filter_classic_templates() { 

        Test.startTest();
        TemplateSearchController tsc = new TemplateSearchController(); 
        List<EmailTemplate> classicTemplates = tsc.filterTemplates('classicTemplates');
        Test.stopTest(); 

        System.assert(classicTemplates.size() > 1);
    }
}

