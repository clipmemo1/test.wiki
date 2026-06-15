```




//alert("this is custom.js tt!");
//console.log('this is custom.js !');

var $editorBody = $('#gollum-editor-body-ace');
var editDiv = $('#gollum-editor-body-ace.ace_text-input');
var editor = ace.edit(editDiv[0], { rtlText: true });
//window.ace_editor = editor;
//console.log('window.ace_editor = => ' + window.ace_editor);

//console.log('function $ ');
if (editor) {
	document.addEventListener('paste', function(event) {
		const items = (event.clipboardData || event.originalEvent.clipboardData).items;
		for (let item of items) {
			if (item.type.indexOf("image") !== -1) {
				//console.log('paste image ');
				const blob = item.getAsFile();
				const reader = new FileReader();

				reader.onload = function() {
					var formData = new FormData();
					var file_name = "img_" + now() + ".png";
					formData.append('file', blob, file_name); // ファイル名を設定

					upload_file(formData, file_name);
				};

				reader.readAsDataURL(blob);

			}
		}
	});
}


function upload_file(formData, file_name) {

	$editorBody.addClass('uploading');
	console.log('upload_file =>' + file_name);
	//http://localhost:4567/gollum/upload_file
	//	http://localhost:4567/gollum/upload_file
	$.ajax({
		url: routePath('upload_file'),
		data: formData,
		cache: false,
		contentType: false,
		processData: false,
		type: 'POST',
		success: function() {
			$editorBody.removeClass('uploading');
			var ext = file_name.split('.').pop().toLowerCase()
			var image_ext = ['jpg', 'jpeg', 'tif', 'tiff', 'png', 'gif', 'svg', 'bmp']
			// Link directly to image files
			uploadDest = uploadDest.replace(/%20/g, ' ');
			if ((image_ext.indexOf(ext) > -1)) {
				var text = '[[/' + uploadDest + '/' + file_name + ']]';
			} else {
				// Add file name to tag for non-image files, to avoid broken image thumbnail
				var text = '[[' + file.name + '|/' + uploadDest + '/' + file_name + ']]';
			}
			window.ace_editor.insert(text);
		},
		error: function(data, textStatus, errorThrown) {
			if (data.status == 409) {
				alert('This file already exists.');
			} else {
				alert('Error uploading file: ' + textStatus + ' ' + errorThrown);

				console.log('error data =>' + data);
			}
			$editorBody.removeClass('uploading');
		}
	});

	return false;
}

function now() {

	var now = new Date();//取得
	var y = now.getFullYear();
	var m = now.getMonth() + 1;
	var d = now.getDate();
	// var w = now.getDay();
	//var wd = ["日","月","火","水","木","金","土"];
	//var youbi = wd[w];
	var h = now.getHours();
	var min = now.getMinutes();
	var s = now.getSeconds();

	return "" + y + "_" + m + d + "_" + h + min + "_" + s;
}

```