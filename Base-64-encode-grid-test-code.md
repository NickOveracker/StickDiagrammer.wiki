foo = UI.diagram.encode();

function _arrayBufferToBase64( buffer ) {
    var binary = '';
    var bytes = new Uint8Array( buffer );
    var len = bytes.byteLength;
    for (var i = 0; i < len; i++) {
        binary += String.fromCharCode( bytes[ i ] );
    }
    return window.btoa( binary );
}

_arrayBufferToBase64(foo);

USE THIS TO COMPRESS/DECOMPRESS:
https://rotemdan.github.io/lzutf8/demo/