<template>
   <div class="download-control">
    <div class=" flex justify-center ">
        <Toast position="top-center" group="headless" class="w-wd9 md:w-wd5 lg:w-wd3 xl:w-wd4" @close="visible = false">
            <template #container="{ message}">
                <section class="flex p-3 gap-3 w-full bg-black/50 rounded-lg shadow-md" >
                    <i class="pi pi-cloud-download text-white text-xl md:text-2xl"></i>
                    <div class="flex flex-col gap-3 w-full">
                        <p class="m-0 font-semibold text-sm lg:text-base leading-none text-white">{{ message.summary }}</p>
                        <p class="m-0 text-base leading-none text-surface-700 dark:text-surface-0">{{ message.detail }}</p>
                        <div class="flex flex-col gap-2">
                            <ProgressBar :value="progress" :showValue="false" :style="{ height: '4px' }"></ProgressBar>
                            <label class="text-right text-xs md:text-sm text-white ">{{ progress }}% {{ status}}</label>
                        </div>
                        <div class="flex gap-3 mb-0 text-xs md:text-base ">
                            <Button :disabled="disableBtn" label="Download File" text class="px-4 py-2 bg-slate-800 text-white text-xs lg:text-base" @click="download()"></Button>
                            <Button label="Cancel" text class="text-white py-2 px-4 bg-red-400" @click="close()"></Button>
                        </div>
                    </div>
                </section>
            </template>
        </Toast>
    </div>
    
    
    
        <button type="button" class="cv-download-btn" @click="downloadPdf">
            <span class="cv-download-btn__content">
                <font-awesome-icon :icon="['fas', 'download']" aria-hidden="true" />
                <span class="font-serif">DOWNLOAD MY CV</span>
            </span>
        </button>
    </div>
</template>

<script>
import {getStorage, ref, getDownloadURL} from "firebase/storage"
// run axios npm 
import axios from 'axios'
// run file-saver npm
import {saveAs} from 'file-saver';


const storage = getStorage()
const starsRef = ref(storage, 'gs://vstore-bb580.appspot.com/Akinpelumi Taiwo CV.pdf');

export default{
    data(){
        return{
            visible:false,
            progress:0,
            status:"fetching file...",
            getlink:'',
            disableBtn:true
        }    
    },
    methods: {
        show(){
            if (!this.visible) {
                this.$toast.add({ severity: 'custom', summary: 'Preparing file...', group: 'headless' });
                this.visible = true;
                this.progress = 0;

                const interval = setInterval(() => {
                    if (this.progress < 100) {
                        this.progress += 20;
                    }else {
                        this.status = "File ready!"
                        this.disableBtn=false
                        clearInterval(interval)
                    }

                    
                }, 950);

            }
        },
        close(){
            this.visible=false
            this.$toast.remove()
            this.progress=0
            this.disableBtn=true
            this.status = "fetching file..."
        },



        // download pdf function
        async downloadPdf(){
            try{
                
                this.getlink = await getDownloadURL(starsRef)
                if(this.getlink != ''){
                    this.show()
                }
                
               
                // when clicked on, create a tag with its own click function to download the file
                // const link = document.createElement('a');
                // link.href = getlink
                // link.download
                // link.click().prevent

                // window.open(getlink,'_download' )

                
            }catch(error){
                console.log("error downloading pdf", error)
            }
        } ,

        download(){
            if(this.getlink != ''){
                 // before proceeding make sure you enable the cors on cloud console
                axios.get(this.getlink, {responseType: 'blob'})
                    .then(response => {
                    saveAs(response.data, 'Akinpelumi Taiwo CV.pdf');
                })
                setTimeout(()=>{
                    this.close()
                }, 1000)
                
            }else{
                this.$toast.add({ severity:'error', summary: 'Error',detail: 'Unable to download file!', life: 3000 });
            }
        }
    },
}


</script>

<style scoped>
.download-control {
    display: flex;
    flex-direction: column;
    align-items: center;
}

.cv-download-btn {
    position: relative;
    isolation: isolate;
    display: inline-flex;
    margin: 30px auto;
    padding: 3px;
    overflow: hidden;
    border: 0;
    border-radius: 20px;
    background: transparent;
    color: #fff;
    cursor: pointer;
    font: inherit;
    font-size: 0.75rem;
    line-height: 1.25;
}

.cv-download-btn::before {
    content: "";
    position: absolute;
    z-index: 0;
    top: 50%;
    left: 50%;
    width: 300%;
    aspect-ratio: 1;
    pointer-events: none;
    background: conic-gradient(
        from 0deg,
        rgb(175, 193, 218) 0deg,
        rgb(11, 2, 17) 110deg,
        rgb(175, 193, 218) 220deg,
        rgb(11, 2, 17) 320deg,
        rgb(175, 193, 218) 360deg
    );
    animation: cv-download-spin 4.5s linear infinite;
}

.cv-download-btn__content {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.75rem 1rem;
    border-radius: 17px;
    background: rgb(68, 95, 131);
    color: #fff;
    white-space: nowrap;
    transition: background-color 200ms ease, box-shadow 200ms ease;
}

.cv-download-btn:hover .cv-download-btn__content {
    background: rgb(57, 81, 112);
    box-shadow: 0 0 12px rgb(175 193 218 / 35%);
}

.cv-download-btn:focus-visible {
    outline: 2px solid rgb(175, 193, 218);
    outline-offset: 4px;
}

@keyframes cv-download-spin {
    from { transform: translate(-50%, -50%) rotate(0deg); }
    to { transform: translate(-50%, -50%) rotate(360deg); }
}

@media (min-width: 768px) {
    .cv-download-btn { font-size: 0.875rem; }
}

@media (min-width: 1024px) {
    .cv-download-btn { font-size: 1rem; }
}

@media (prefers-reduced-motion: reduce) {
    .cv-download-btn::before { animation: none; }
    .cv-download-btn__content { transition: none; }
}
</style>