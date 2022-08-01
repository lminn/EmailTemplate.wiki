Welcome to the EmailTemplate wiki!

//CSS
.slds-modal__container {
    max-width: 80rem !important;
    width: 80% !important;
    max-height: 60rem !important;
    height: 60rem !important; 
}

//HTNL

<template>
    <section role="dialog" tabindex="-1" aria-labelledby="modal-heading-01" aria-modal="true" aria-describedby="modal-content-id-1" class="slds-modal slds-fade-in-open">
        <div class="slds-modal__container">
            <header class="slds-modal__header">
                <button class="slds-button slds-button_icon slds-modal__close slds-button_icon-inverse" title="Close" onclick={hideModalBox}>
                <lightning-icon icon-name="utility:close"
                    alternative-text="close"
                    variant="inverse"
                    size="small" ></lightning-icon>
                <span class="slds-assistive-text">Close</span>
                </button>
                <h2 id="modal-heading-01" class="slds-text-heading_medium slds-hyphenate">Insert Email Template</h2>
            </header>
            <div class="slds-modal__content slds-p-around_medium" id="modal-content-id-1">
                <div class="slds-grid slds-gutters">
                    <div class="slds-col slds-size_1-of-5 slds-var-p-around_medium">
                        <lightning-combobox
                            name="progress"
                            label="Templates"
                            value={filterName}
                            placeholder="My Lightning Templates"
                            options={templateOptions}
                            onchange={handleChangeTemplate}>
                        </lightning-combobox>
                    </div>
                    <div class="slds-col slds-size_1-of-5">
                    </div>
                    <div class="slds-col slds-size_1-of-5">
                    </div>
                    <div class="slds-col slds-size_1-of-5 slds-var-p-around_medium">
                        <lightning-combobox
                            name="progress"
                            label="Template Folders"
                            value={folderName}
                            placeholder="All"
                            options={folderOptions}
                            onchange={handleChangeFolder}>
                        </lightning-combobox>
                    </div>
                    <div class="slds-col slds-size_1-of-5 slds-var-p-around_medium">
                        <lightning-input type="text"
                           value={searchValue}
                           label="Search"
                           placeholder="Search Templates..."
                           onchange={handleSearchTemplate}
                           >
                        </lightning-input>
                     </div>
                </div>
                <div>
                    <lightning-datatable
                            key-field="id"
                            hide-checkbox-column="true"
                            data={data}
                            columns={columns}>
                    </lightning-datatable>
                </div>
            </div>
            <footer class="slds-modal__footer">
                <button class="slds-button slds-button_neutral" onclick={hideModalBox}>Cancel</button>
             </footer>
        </div>
    </section>
    <div class="slds-backdrop slds-backdrop_open"></div>
</template>

//JS
import { LightningElement, track } from 'lwc';
import filterTemplates from '@salesforce/apex/TemplateSearchController.filterTemplates';
import searchKeyword from '@salesforce/apex/TemplateSearchController.searchAllTemplates';

const columns = [
    { 
        label: 'Name', fieldName: 'TemplateURL', type: 'url',
            typeAttributes: {
                label: {
                    fieldName: 'Name'
                }
            }
    },
    { label: 'Name', fieldName: 'Name' },
    { label: 'Description', fieldName: 'Description' },
    { label: 'Folder', fieldName: 'FolderName' }
];

export default class TemplateSearch extends LightningElement {

    @track data = [];
    @track error; 
    @track columns = columns;
    @track filterName = 'myTemplates';
    @track folderName = 'allTemplates';
    @track searchValue = ''; 
    @track showModal;  

    connectedCallback() {
        console.log('connected call *');
        this.handleFilter();
    }

    get templateOptions() {
        return [
            { label: 'My Lightning Templates', value: 'myTemplates' },
            { label: 'All Lightning Templates', value: 'lightningTemplates' },
            { label: 'All Classic Templates', value: 'classicTemplates' },
        ];
    }

    get folderOptions() {
        return [
            { label: 'All', value: 'allTemplates' },
            { label: 'Private Email Templates', value: 'privateTemplates' },
            { label: 'Public Email Templates', value: 'publicTemplates' },
        ];
    }

    handleSearchTemplate(event) {
        this.searchValue = event.detail.value;
        console.log('searchValue change ' + this.searchValue);
        this.handleSearch(); 
    }

    handleChangeTemplate(event) {
        this.filterName = event.detail.value;
        console.log('filter name change ' + this.filterName);
        this.handleFilter(); 
    }

    handleChangeFolder(event) {
        this.folderName = event.detail.value;
        console.log('folder name change ' + this.folderName);
        this.handleFilter(); 
    }

    handleFilter() {
        console.log('handle filter *');
        filterTemplates({ filterName : this.filterName })
            .then(result => {
                console.log('result*' + JSON.stringify(result));
                this.data = result;
                if(this.data){
                    this.data.forEach(item => item['TemplateURL'] = '/lightning/r/EmailTemplate/' +item['Id'] +'/view');
                }
            })
            .catch(error => {
                console.log('error*' + error);
                this.error = error;
            });
    }

    handleSearch() {
        searchKeyword({ keyword : this.searchValue })
        .then(result => {
            console.log('result*' + JSON.stringify(result));
            this.data = result;
            if(this.data){
                this.data.forEach(item => item['TemplateURL'] = '/lightning/r/EmailTemplate/' +item['Id'] +'/view');
            }
        })
        .catch(error => {
            console.log('error*' + error);
            this.error = error;
        });
    }

    hideModalBox(){
        this.showModal = false; 
    }
}

//<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>55.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__RecordPage</target>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
