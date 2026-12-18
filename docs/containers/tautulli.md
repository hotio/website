---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag475" onclick="CopyToClipboard('tag475');return false;" class="tag-decoration">release</div><div id="tag31003" onclick="CopyToClipboard('tag31003');return false;" class="tag-decoration">release-dcd414c</div><div id="tag16944" onclick="CopyToClipboard('tag16944');return false;" class="tag-decoration">release-2.19.2</div><div id="tag17851" onclick="CopyToClipboard('tag17851');return false;" class="tag-decoration">release-v2</div><div id="tag27645" onclick="CopyToClipboard('tag27645');return false;" class="tag-decoration">release-v2.19</div><div id="tag3216" onclick="CopyToClipboard('tag3216');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/dcd414c37cfe7cdcdf9285f52e3ded35d8398485" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50212710980" target="_blank">2026-12-18 02:51:57</a></td></tr>
<tr><td><div id="tag12981" onclick="CopyToClipboard('tag12981');return false;" class="tag-decoration">testing</div><div id="tag26718" onclick="CopyToClipboard('tag26718');return false;" class="tag-decoration">testing-beacdbb</div><div id="tag15445" onclick="CopyToClipboard('tag15445');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag25944" onclick="CopyToClipboard('tag25944');return false;" class="tag-decoration">testing-v2</div><div id="tag18521" onclick="CopyToClipboard('tag18521');return false;" class="tag-decoration">testing-v2.19</div><div id="tag5303" onclick="CopyToClipboard('tag5303');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/beacdbb6c7ca9dc5649d55f5a143dbb5aea0b76a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50212727532" target="_blank">2026-12-18 02:52:00</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
