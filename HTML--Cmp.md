`<template>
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
</template>`