# Video Compression Extension for Thingworx

This is a thingworx sdk extension that uses [ffmpeg](https://www.ffmpeg.org/) to compress video.

## Usage

### Initialization
1. Create a new thing using the `VideoConversionThingTemplate` template.
2. Go to configuration and provide the path to the folder with the ffmpeg binary
3. Provide the ffmpeg arguments that are used when user doesn't specify custom ones
4. Test the configuration by running the `GetFFmpegVersion` service.

### Runtime usage

Using the thing created above is quite simple. Only once conversion happens at a time. Two services are of importance:
* `AddVideoProcessingJob`: Creates a new processing job and add it to the queue. The service returns a infotable row with the job id. The following parameters are needed
    * `sourceFileRepo` - File repository where the file to convert is
    * `sourceFilePath` - Path to the file to convert
    * `targetFileRepo` - File repository where to store the converted file
    * `targetFilePath` - Path to the file to converted
    * `arguments`      - If provided, the arguments that are passed to ffmpeg for conversion. If not provided, the ones in the configuration are used.
* `CancelProcessingJob`:  Cancels a job, if queued or running.
    * `jobId`          - Job to cancel
    
When a job is completed, two events can trigger and be subscribed:
* `ProcessingFinished`: a job has finished, and the conversion was successful.
* `ProcessingFailed`: a job has finished but has thrown an error. The `message` column contains information about why it failed.

The `ProcessingQueue` property contains information about the jobs that have completed, are in queue, or are being processed.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
