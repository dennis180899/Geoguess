<template>
    <v-dialog
        :value="this.visibility"
        scrollable
        :fullscreen="$viewport.width < 450"
        @input="$emit('change-visibility')"
    >
        <v-card class="dialog-html-upload">
            <v-btn class="close-btn" icon @click="$emit('change-visibility')">
                <v-icon>mdi-close</v-icon>
            </v-btn>
            <v-card-title>
                <p>{{ $t('DialogHtmlUpload.title') }}</p>
            </v-card-title>
            <v-card-text>
                <v-row no-gutters class="dialog-html-upload__row">
                    <v-col md="6" sm="12" class="mr-6">
                        <v-radio-group v-model="type" row>
                            <v-radio
                                :label="$t('DialogHtmlUpload.text')"
                                value="text"
                            />
                            <v-radio
                                :label="$t('DialogHtmlUpload.url')"
                                value="url"
                            />
                            <v-radio
                                :label="$t('DialogHtmlUpload.file')"
                                value="file"
                            />
                        </v-radio-group>
                        <v-file-input
                            v-if="type === 'file'"
                            v-model="file"
                            :label="$t('DialogHtmlUpload.fileLabel')"
                            prepend-icon="mdi-code-tags"
                            accept=".html,.htm"
                        />
                        <v-text-field
                            v-else-if="type === 'url'"
                            v-model="url"
                            placeholder="https://example.com/page.html"
                            :label="$t('DialogHtmlUpload.urlLabel')"
                            type="text"
                            :rules="rulesUrl"
                        />
                        <v-textarea
                            v-else
                            :value="htmlContent"
                            :placeholder="placeholderHtml"
                            rows="15"
                            filled
                            clearable
                            :loading="loading"
                            @input="onChangeTextArea"
                        />
                        <v-row class="mt-4">
                            <v-btn
                                class="mr-2"
                                color="primary"
                                @click="previewHtml"
                                :disabled="!htmlContent"
                            >
                                <v-icon left dark> mdi-eye </v-icon>
                                {{ $t('DialogHtmlUpload.preview') }}
                            </v-btn>
                            <v-btn
                                class="mr-2"
                                color="secondary"
                                @click="downloadHtml"
                                :disabled="!htmlContent"
                            >
                                <v-icon left dark> mdi-cloud-download </v-icon>
                                {{ $t('DialogHtmlUpload.download') }}
                            </v-btn>
                            <v-btn
                                color="error"
                                @click="clean"
                            >
                                {{ $t('DialogHtmlUpload.clean') }}
                            </v-btn>
                        </v-row>
                    </v-col>
                    <v-col>
                        <div class="html-preview-container">
                            <v-alert
                                v-if="previewError"
                                type="error"
                                transition="out-in"
                            >
                                {{ previewError }}
                            </v-alert>
                            <iframe
                                v-else-if="showPreview && htmlContent"
                                class="html-preview"
                                :srcdoc="htmlContent"
                                sandbox="allow-scripts allow-same-origin"
                            />
                            <div v-else class="html-preview-placeholder">
                                <v-icon large color="grey">mdi-code-tags</v-icon>
                                <p>{{ $t('DialogHtmlUpload.previewPlaceholder') }}</p>
                            </div>
                        </div>
                    </v-col>
                </v-row>
            </v-card-text>
            <v-card-actions>
                <div class="flex-grow-1" />
                <v-btn dark color="primary" @click="$emit('change-visibility')">
                    {{ $t('DialogHtmlUpload.OK') }}
                </v-btn>
            </v-card-actions>
        </v-card>
    </v-dialog>
</template>

<script>
import { validURL } from '@/utils';
import { download } from '../../utils';

export default {
    name: 'DialogHtmlUpload',
    props: {
        visibility: Boolean,
    },
    data() {
        return {
            rulesUrl: [(value) => validURL(value)],
            type: 'text',
            file: null,
            url: '',
            htmlContent: '',
            loading: false,
            showPreview: false,
            previewError: null,
        };
    },
    computed: {
        placeholderHtml() {
            return this.loading ? '' : htmlExample;
        },
    },
    methods: {
        onChangeTextArea(e) {
            this.htmlContent = e;
            this.showPreview = false;
            this.previewError = null;
        },
        async loadHtmlFromUrl(url) {
            this.loading = true;
            this.previewError = null;
            try {
                const response = await fetch(url);
                if (!response.ok) {
                    throw new Error('Failed to load HTML from URL');
                }
                const content = await response.text();
                this.htmlContent = content;
                this.showPreview = false;
            } catch (error) {
                this.previewError = this.$t('DialogHtmlUpload.urlError');
                console.error('Error loading HTML from URL:', error);
            } finally {
                this.loading = false;
            }
        },
        previewHtml() {
            if (!this.htmlContent) {
                return;
            }
            this.previewError = null;
            this.showPreview = true;
        },
        downloadHtml() {
            if (!this.htmlContent) {
                return;
            }
            download(
                this.htmlContent,
                'uploaded_' + new Date().toISOString() + '.html',
                'text/html'
            );
        },
        clean() {
            this.htmlContent = '';
            this.url = '';
            this.file = null;
            this.showPreview = false;
            this.previewError = null;
        },
    },
    watch: {
        file(file) {
            if (typeof file === 'object' && !!file.text) {
                this.loading = true;
                file.text()
                    .then((content) => {
                        this.htmlContent = content;
                        this.showPreview = false;
                        this.previewError = null;
                    })
                    .catch((error) => {
                        this.previewError = this.$t('DialogHtmlUpload.fileError');
                        console.error('Error reading file:', error);
                    })
                    .finally(() => {
                        this.loading = false;
                    });
            }
        },
        url(value) {
            if (value && validURL(value)) {
                this.loadHtmlFromUrl(value);
            }
        },
    },
    async mounted() {
        if ('launchQueue' in window) {
            launchQueue.setConsumer((launchParams) => {
                if (
                    !Array.isArray(launchParams.files) ||
                    launchParams.files.length !== 1
                ) {
                    return;
                }
                launchParams.files[0].getFile().then((f) => {
                    this.loading = true;
                    f.text()
                        .then((content) => {
                            this.htmlContent = content;
                            this.showPreview = false;
                            this.previewError = null;
                        })
                        .catch((error) => {
                            this.previewError = this.$t('DialogHtmlUpload.fileError');
                            console.error('Error reading file:', error);
                        })
                        .finally(() => {
                            this.loading = false;
                        });
                });
            });
        }
    },
};

const htmlExample = `<!DOCTYPE html>
<html>
<head>
    <title>Beispiel HTML</title>
</head>
<body>
    <h1>Willkommen</h1>
    <p>Dies ist ein Beispiel HTML-Code.</p>
</body>
</html>`;
</script>
<style lang="scss" scoped>
.dialog-html-upload {
    background: #fffaec;
}

.html-preview-container {
    height: 550px;
    border: 1px solid rgba(0, 0, 0, 0.12);
    border-radius: 4px;
    overflow: auto;
    background: white;
}

.html-preview {
    width: 100%;
    height: 100%;
    border: none;
    min-height: 550px;
}

.html-preview-placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    color: grey;
    p {
        margin-top: 16px;
    }
}

@media (max-width: 400px) {
    .v-card__text {
        width: calc(100% - 25px);
    }
    .dialog-html-upload__row {
        display: block;
    }
}
</style>
