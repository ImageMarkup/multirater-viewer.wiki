Welcome to the multirater-viewer wiki!


Here's the various endpoints I am using in this project to pull data from the ISIC Archive API


#Get List of Studies

var study_url = 'https://isic-archive.com/api/v1/study'

#Get List of Images in a Study
var get_img_list_url = 'https://isic-archive.com/api/v1/study/' + avail_studies_dict[this.value]['_id'] + '/images/';


