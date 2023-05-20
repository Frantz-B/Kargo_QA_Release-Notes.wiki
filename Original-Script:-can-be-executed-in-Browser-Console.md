# Script Version that can be executed in Browser console
Make sure to have `moments.js` loaded either in html page or put its code in console before executing script in Browser console.  All you have to do is modify the following variables so that you generate notes for the project and release tag you want:
* `projectKey`
* `releaseVersion`

_

```javascript
// Pls modify projectKey and releaseVersion variables
let projectKey = 'kam-ui';
let releaseVersion = 'v0.20.0'; // expecting string to contain number format '#.#.#'

let gitHubBaseUrl = "https://api.github.com/repos";
let jiraBaseUrl = "https://kargo1.atlassian.net/browse/";
let milestoneSearchEndpoint = '/milestones?state=all&per_page=100';
let releaseSearchEndpoint = '/releases?per_page=100';
let token = "token 14e8f15d802b67e7c39bef5810cd6875a222e598"; // my token
let projectList = { 
    KM: {
        shortName: 'KM',
        githubName: 'ControlPanel',
        longName: 'Kargo Marketplace',
        jiraShortName: 'KM'
    },
    DM: {
        githubName: 'deal-manager',
        longName: 'Deal-Manager',
        jiraShortName: 'DM'
    },
    KBR: {
        githubName: 'kbr-builder',
        longName: 'Kargo Brand Study Builder',
        jiraShortName: 'KBR'
    },
    "DEAL-SYNC": {
        githubName: 'deal-sync',
        longName: 'Deal-Sync Service for Deal Manager',
        jiraShortName: 'DM'
    },
    "SYNC-DIFF": {
        githubName: 'sync-diff',
        longName: 'Sync-Diff Service for Kargo Marketplace',
        jiraShortName: 'KM'
    },
    KAM: {
        githubName: 'kam',
        longName: 'Altice `Backend`',
        jiraShortName: 'ALT'
    },
    "KAM-UI": {
        githubName: 'kam-ui',
        longName: 'Altice `Frontend`',
        jiraShortName: 'ALT'
    },
    IN: {
        githubName: 'integrations-hub',
        longName: 'Integrations Hub',
        jiraShortName: 'IN'
    }
};

function getReleaseType() {
    let releaseProject = {};
    let releaseNumberArray = releaseVersion.match(/\d+/g); // Drops text from string
    releaseProject.version = releaseNumberArray.join('.'); // Yields number in format '#.#.#'
    
    if (!!releaseNumberArray.length === 3) {
        throw new Error('release version should follow format #.#.#');
    }
    if(!parseInt(releaseNumberArray[2])) {
        releaseProject.type = 'build'
        releaseProject.icon = ':fire:'
    } else {
        releaseProject.type = 'patch';
        releaseProject.icon = ':hotsprings:';
    }
    return releaseProject;
};
let release = getReleaseType();
let project = projectList[projectKey.toUpperCase()];

async function requestOptions(endPoint, methodType, methodBody) {
    let apiResponse;
    let myHeaders = new Headers();
    myHeaders.append("Authorization", token);

    let options = {
        method: methodType,
        headers: myHeaders,
        body: methodBody
    };
    let url = `${gitHubBaseUrl}/KargoGlobal/${project.githubName}`;
    if(endPoint) url += endPoint;
    await fetch(url, options)
        .then(response => response.json())
        .then(result => {apiResponse = result})  //figure out what to do
        .catch(error => {apiResponse = error});
    return apiResponse;
};

async function getMileStoneNumber() { // Created this incase milestone was close earlier than suppose
    let pageNumber = 1;
    let milestone = '';
    while (pageNumber < 7) {
        let milestoneSearchResults = await requestOptions(`${milestoneSearchEndpoint}&page=${pageNumber}`);
        milestone = milestoneSearchResults.filter(milestoneElement => milestoneElement.title.includes(release.version))[0];
        if (milestone) {
            console.log('Yo, found Milestone on page: ' + pageNumber);
            break;
        }
        pageNumber++
    }
    if (!milestone) throw new Error('Milestone Not found in 1st 6 pages');
    return milestone.number;
};
let milestoneNumber = await getMileStoneNumber();
let milestonePrsUrl = `/issues?milestone=${milestoneNumber}&state=closed&per_page=100`;
let collectionOfPRs = await requestOptions(milestonePrsUrl);

let releaseId;
let releaseSearchResponse = await requestOptions(releaseSearchEndpoint);
function getReleaseDate() { // Created this incase milestone was close earlier than suppose
    let releaseTag = releaseSearchResponse.filter(releaseTagElement => releaseTagElement.tag_name.includes(release.version))[0];
    if (!releaseTag) throw new Error('Release Tag Not found in 1st 100-set or Tag needs to be Released');
    releaseId = `${releaseSearchEndpoint}/${releaseTag.id}`;
    return releaseTag.published_at;
};
let releaseDate = getReleaseDate();
let gitReleaseDate = `${moment(releaseDate).format('MMMM DD, YYYY [at] h:mma')} EST`;
let slackReleaseDate = moment(releaseDate).format('MM/DD');

let gitHubString = '';
let slackString = '';
let storiesGit = [];
let stories = [];
let bugGit = [];
let bug = [];
let dvGit = [];
let dv = [];

collectionOfPRs.forEach( pullRequest => {
    let prText = pullRequest.title;
    let project_id = prText.match(/[a-zA-Z]+\s?.\s?[0-9]{1,}/g); // plucking just Jira ticket_id
    let ticketTitle = prText.replace(/((\[?(([a-zA-Z]+)*[ -]*\d+)\]*)[ -:]*)/g, '');
    let pr_id = pullRequest.number;

    gitHubString += '*';
    slackString += '> •';

    if (!!project_id) {
        project_id.forEach(id => {
            id = id.toUpperCase();
            gitHubString += ` [[${id}]]`;
            gitHubString += `(${jiraBaseUrl + id})`;
            slackString += ` [${id}]`;
        });
    } else {
        project_id = '👺 No Ticket';
        gitHubString += ` [${project_id}]`;
        slackString += ` [${project_id}]`;
    }

    gitHubString += ' - ';
    gitHubString += ticketTitle.replace(/['"]+/g, ':');
    gitHubString += `    (PR - #${pr_id})`;
    slackString += ' - ';
    slackString += ticketTitle.replace(/['"]+/g, ':');

    if (!pullRequest.labels[0]) throw new Error('There are PR(s) missing labels')
    if (pullRequest.labels[0].name === 'WIP') {
        dvGit.push(gitHubString);
        dv.push(slackString);
        gitHubString = '';
        slackString = '';
    } else if (pullRequest.labels[0].name === 'bug') {
        bugGit.push(gitHubString);
        bug.push(slackString);
        gitHubString = '';
        slackString = '';
    } else {
        storiesGit.push(gitHubString);
        stories.push(slackString);
        gitHubString = '';
        slackString = '';
    }
});

let gitMarkDown = `### ${release.type.toUpperCase()} RELEASE\n` + `* Build version ${release.version} on ${gitReleaseDate}\n\n`
let gitApiMarkDown = `### ${release.type.toUpperCase()} RELEASE\\n` + `* Build version ${release.version} on ${gitReleaseDate}\\n\\n`
let slackMarkDown = `${release.icon} *${project.longName} Release v${release.version}* ${release.icon} \n${project.jiraShortName}: (released Today ${slackReleaseDate})\n`
if (storiesGit.length) gitMarkDown += '### STORIES\n' + storiesGit.join('\n');
if (storiesGit.length) gitApiMarkDown += '### STORIES\\n' + storiesGit.join('\\n');
if (storiesGit.length) gitMarkDown += '\n\n';
if (storiesGit.length) gitApiMarkDown += '\\n\\n';
if (bugGit.length) gitMarkDown += '### BUGS\n' + bugGit.join('\n');
if (bugGit.length) gitApiMarkDown += '### BUGS\\n' + bugGit.join('\\n');
if (bugGit.length) gitMarkDown += '\n\n';
if (bugGit.length) gitApiMarkDown += '\\n\\n';
if (dvGit.length) gitMarkDown += '### Work In Progress\n' + dvGit.join('\n');
if (dvGit.length) gitApiMarkDown += '### Work In Progress\\n' + dvGit.join('\\n');
if (stories.length) slackMarkDown += '_*Stories:*_\n' + stories.join('\n');
if (stories.length) slackMarkDown += '\n\n'
if (bug.length) slackMarkDown += '_*Bugs:*_\n' + bug.join('\n');
if (bug.length && dv.length) slackMarkDown += '\n\n'
if (dv.length) slackMarkDown += '_*WIP:*_\n' + dv.join('\n');
slackMarkDown += `\n\n:lock_with_ink_pen: - https://github.com/KargoGlobal/${project.githubName}/releases/tag/v${release.version}`
console.log(slackMarkDown);
console.log(gitMarkDown);

// Once 'gitMarkDown' looks good, uncomment the next line
async function updateGitHub() {
    await requestOptions(releaseId.replace('?per_page=100',''), 'PATCH', `{"body":"${gitApiMarkDown}"}`);
};
```