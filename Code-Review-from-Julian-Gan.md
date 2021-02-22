Extensive 😁  Code Review from Julian Gan - domo

```javascript
// Pls modify projectKey and releaseVersion variables
let projectKey = 'kam';
// use const over let
let releaseVersion = 'v0.20.0'; // expecting string to contain number format '#.#.#'
// use const over let
let gitHubBaseUrl = "https://api.github.com/repos";
// use const over let
let jiraBaseUrl = "https://kargo1.atlassian.net/browse";
// use const over let
let milestoneSearchEndpoint = '/milestones?state=all&per_page=100';
// use const over let
let releaseSearchEndpoint = '/releases?per_page=100';
// use const over let
let token = "token 14e8f15d802b67e7c39bef5810cd6875a222e598"; // my token
// use const over let
let projectList =[
    {
        shortName: 'KM',
        githubName: 'ControlPanel',
        longName: 'Kargo Marketplace',
        jiraShortName: 'KM'
    },
    {
        shortName: 'DM',
        githubName: 'deal-manager',
        longName: 'Deal-Manager',
        jiraShortName: 'DM'
    },
    {
        shortName: 'KAM',
        githubName: 'kam',
        longName: 'Altice `Backend`',
        jiraShortName: 'ALT'
    },
    {
        shortName: 'KAM-UI',
        githubName: 'kam-ui',
        longName: 'Altice `Frontend`',
        jiraShortName: 'ALT'
    }
];
// use const over let
// consider changing this to a map instead of array
//////////////////////// Example Start ////////////////////////////////
/**
 * personal preference, use function keyword for better clarity of what the
 * variable name is doing instead of writing an arrow function
 */
function getReleaseType() {
    // use Regex.replace() so that you won't need to deal with arrays
    const releaseProject = {
        version: releaseVersion.replace(/[a-z]+/g, ''), // Drops text from string
    };
    // source: https://regexr.com/39s32
    // this regex checks for pre-releases and other metadata as well
    const semVerRegex = RegExp(/^((([0-9]+)\.([0-9]+)\.([0-9]+)(?:-([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?)(?:\+([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?)$/)
    const {version} = releaseProject;
    // Regex.test() returns a boolean, which is better than checking for array length
    if (semVerRegex.test(version)) {
        throw new Error('Release version: %s does not follow SemVer specification.', version);
    }
    // Not sure what's a good way to do this
    // split by the '.' to get [1, 2, 0] for '1.2.0', and pop the last one
    // that will give you 0, and cast it to Number. You can opt to use parseInt as
    // well but since regex already removed all alpha, the result would be the same
    if (Number(version.split('.').pop())) {
        releaseProject.type = 'build';
        releaseProject.icon = ':fire:';
    } else {
        releaseProject.type = 'patch';
        releaseProject.icon = ':hotsprings:';
    }
    return releaseProject;
};
//////////////////////// Example End ////////////////////////////////
let getReleaseType = () => {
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
// consider renaming this, this is more of a release config than a type?
let release = getReleaseType();
// use const over var
let project = projectList.find(({ shortName }) => shortName === projectKey.toUpperCase());
/**
 * I don't see where 'shortName' is coming from, but if you change projectList into a map instead of an array
 * you can just find by doing projectList[`${shortName}`]
 */
// let endPoint = '/issues?milestone=30&state=closed&per_page=100';
// this was commented out, not needed?
//////////////////////// Example Start ////////////////////////////////
async function request(endPoint, method = 'GET', body = {}) {
    if !(endpoint) {
        throw New Error("Endpoint was not supplied")
    }
    const headers = new Headers();
    headers.set("Authorization", token);
    // use set() instead of append() as append adds to existing values
    // as set overwrites the value
    const options = {method, headers, body};
    // if you change the function param to match what you need in this object
    // you can just a shorthand to create the options object
    let url = `${gitHubBaseUrl}/KargoGlobal/${project.githubName}`;
    url = (endpoint) ? `${url}${endpoint}` : url
    // can use a ternary here
    const httpResponse = await fetch(url, options)
    // since you're using async/await, you can omit using .then() and just assign each step into a variable.
    // error handling can be done in a few ways. Either catch here and do something, or leave it
    // and it will 'bubble up' to the caller.
    // this example will leave it and let the caller deal with it.
    return httpResponse.json();
};
//////////////////////// Example End ////////////////////////////////
let requestOptions = async (endPoint, methodType, methodBody) => {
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
// consider renaming, this is making an external call, so maybe just request() will do
// requestOptions makes it sound like it's just returning an config to be used for actual request
// Also, note that fetch() is a browser API, if you're going to turn this into a CLI, assuming
// node.js, you'd have rewrite this function into something that is node.js compatible
let milestoneSearchResults = await requestOptions(milestoneSearchEndpoint);
// use const vs. let
//////////////////////// Example Start ////////////////////////////////
function getMileStoneNumber(version, milestones) { // Created this incase milestone was close earlier than suppose
    // use function param instead of relying on global variable "release"
    const milestone = milestones.find(milestone => milestone.title.includes(version));
    // use find instead of filter because find returns first match whereas filter returns an array
    return milestone.number || 0;
    // milestone may be undefine, so set a default return value if nothing was found
};
//////////////////////// Example End ////////////////////////////////
let getMileStoneNumber = () => { // Created this incase milestone was close earlier than suppose
    let milestone = milestoneSearchResults.filter(milestoneElement => milestoneElement.title.includes(release.version))[0];
    return milestone.number;
};
let milestoneNumber = getMileStoneNumber();
// use const vs. let
let milestonePrsUrl = `/issues?milestone=${milestoneNumber}&state=closed&per_page=100`;
// use const vs. let
let collectionOfPRs = await requestOptions(milestonePrsUrl);
// use const vs. let
let releaseId;
let releaseSearchResponse = await requestOptions(releaseSearchEndpoint);
// use const vs. let
let getReleaseDate = () => { // Created this incase milestone was close earlier than suppose
    // consider using function keyword instead of arrow function
    let releaseTag = releaseSearchResponse.filter(releaseTagElement => releaseTagElement.tag_name.includes(release.version))[0];
    // encapsulate this function by using function params instead of using values from upper scope
    // use find() instead of filter()
    // handle case when find() returns undefined
    releaseId = `${releaseSearchEndpoint}/${releaseTag.id}`;
    // don't set a variable from an upper scope inside a function. Functions should be encapsulated
    return releaseTag.published_at;
    // handle case when releaseTag is undefined
};
let releaseDate = getReleaseDate();
// use const vs. let
let gitReleaseDate = `${moment(releaseDate).format('MMMM DD, YYYY [at] h:mma')} EST`;
// moment is an external dependency not native to browser, use Date instead
let slackReleaseDate = moment(releaseDate).format('MM/DD');
// use Date instead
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
        // no need to double negate, JS internally already coerce the values into a boolean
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
    gitHubString += ticketTitle;
    gitHubString += `    (PR - #${pr_id})`;
    // there's spaces in here?
    slackString += ' - ';
    slackString += ticketTitle;
    if (pullRequest.labels[0].name === 'WIP') {
        // can use pop() and check if it's not undefined
        dvGit.push(gitHubString);
        dv.push(slackString);
        gitHubString = '';
        slackString = '';
    }
    if (pullRequest.labels[0].name === 'bug') {
        // can use pop() and check if it's not undefined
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
// I don't have enough context to give suggestions for this, but you can use comments from above to improve this
let gitMarkDown = `### ${release.type.toUpperCase()} RELEASE\n` + `* Build version ${release.version} on ${gitReleaseDate}\n\n`
let gitApiMarkDown = `### ${release.type.toUpperCase()} RELEASE\\n` + `* Build version ${release.version} on ${gitReleaseDate}\\n\\n`
let slackMarkDown = `${release.icon} *${project.longName} Release v${release.version}* ${release.icon} \n${project.jiraShortName}: (released Today ${slackReleaseDate})\n`
if (storiesGit.length) gitMarkDown += '### STORIES\n' + storiesGit.join('\n');
if (storiesGit.length) gitApiMarkDown += '### STORIES\\n' + storiesGit.join('\\n');
if (bugGit.length) gitMarkDown += '\n\n### BUGS\n' + bugGit.join('\n');
if (bugGit.length) gitApiMarkDown += '\\n\\n### BUGS\\n' + bugGit.join('\\n');
if (dvGit.length) gitMarkDown += '\n\n### Work In Progress\n' + dvGit.join('\n');
if (dvGit.length) gitApiMarkDown += '\\n\\n### Work In Progress\\n' + dvGit.join('\\n');
if (stories.length) slackMarkDown += '_*Stories:*_\n' + stories.join('\n');
if (bug.length) slackMarkDown += '\n\n_*Bugs:*_\n' + bug.join('\n');
if (dv.length) slackMarkDown += '\n\n_*WIP:*_\n' + dv.join('\n');
console.log(slackMarkDown);
console.log(gitMarkDown);
// Once 'gitMarkDown' looks good, uncomment the next line
let updateGitHub = async () => {
    await requestOptions(releaseId, 'PATCH', `{"body":"${gitApiMarkDown}"}`);
};
// no need to wrap this inside a function, if you don't need the return value and just want to fire
// and forget, just:
// await requestOptions(releaseId, 'PATCH', {body: gitApiMarkDown});
// I would recommend getting the return value so that you know if something succeeded or failed
//////////////////////// Example Start ////////////////////////////////
const response = await requestOptions(releaseId, 'PATCH', {body: gitApiMarkDown});
if (response) {
    console.log("Release notes has been successfully submitted")
}
//////////////////////// Example End ////////////////////////////////

```