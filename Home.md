## HEVC over RTMP
Adobe was not specifies that HEVC over RTMP until now. but it's very easy to extend the CodecID in the RTMP protocol.

### VIDEODATA

| Field | Type | Comment |
| :---: | :---: | :---: |
| FrameType | UB[4] |  <p align="left">Frame Type Type of video frame. The following values are defined:</p><p align="left">1 = key frame (for AVC and HEVC, a seekable frame)</p><p align="left">2 = inter frame (for AVC and HEVC, a non-seekable frame)</p><p align="left">3 = disposable inter frame (H.263 only)</p><p align="left">4 = generated key frame (reserved for server use only)</p><p align="left">5 = video info/command frame</p> |
| CodecID | UB[4] | <p align="left">Codec Identifier. The following values are defined:</p><p align="left">2 = Sorenson H.263</p><p align="left">3 = Screen video</p><p align="left">4 = On2 VP6</p><p align="left">5 = On2 VP6 with alpha channel</p><p align="left">6 = Screen video version 2</p><p align="left">7 = AVC</p><p align="left">12=HEVC</p> |
| HEVCPacketType | <p align="left">If CodecID == 12</p> &emsp;&emsp; HEVCVIDEOPACKET | <p align="left">Video frame payload or UI8 (see note following tables)</p> | 

### HEVCVIDEOPAKCET

| Field | Type | Comment |
| :---: | :---: | :---: |
| HEVCPacketType | UI8 | <p align="left">The following values are defined:</p><p align="left">0 = HEVC sequence header</p><p align="left">1 = HEVC NALU</p><p align="left">2 = HEVC end of sequence (lower level NALU sequence ender is not required or supported)</p> |
| CompositionTime | SI24 | <p align="left">if HEVCPacketType == 1</p><p align="left">&emsp;&emsp;Composition time offset</p><p align="left">else</p><p align="left">&emsp;&emsp;0</p> |
| Data | UI8[n] | <p align="left">if HEVCPacketType == 0</p><p align="left">&emsp;&emsp;HEVCDecoderConfigurationRecord</p><p align="left">else if HEVCPacketType == 1</p><p align="left">&emsp;&emsp;One or more NALUs (can be indevidual slices per FLV packets; that is, full frames are not strictly required)</p><p align="left">else if HEVCPacketType == 2</p><p align="left">&emsp;&emsp;Empty</p> |